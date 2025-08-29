
# 📘 Guía: Respaldar, copiar y restaurar una base de datos MSSQL usando un SSD externo

Este documento detalla el paso a paso para **respaldar** una base de datos de **SQL Server**, copiar el backup a un **SSD externo** y **restaurarlo** en otro equipo.

---

## **1) En ORIGEN (PROD): hacer FULL BACKUP directo al SSD**

El backup es **online**: no necesitas detener la base de datos.  
`COPY_ONLY` no altera la cadena de backups y `CHECKSUM` valida la integridad.

### **1.1 Verifica versión y recovery model (opcional)**

```sql
SELECT @@VERSION as sql_version;
SELECT name, recovery_model_desc 
FROM sys.databases 
WHERE name = N'TU_DB_PROD';
```

### **1.2 Crea el FULL backup en el SSD externo**

#### **Windows** (ruta ejemplo `E:\Backups`)
```sql
DECLARE @db sysname = N'TU_DB_PROD';
DECLARE @ts varchar(20) = CONVERT(varchar(8), GETDATE(), 112) + '_' +
                          REPLACE(CONVERT(varchar(8), GETDATE(), 108), ':','');
DECLARE @bak nvarchar(400) = N'E:\Backups\' + @db + N'_FULL_' + @ts + N'.bak';

BACKUP DATABASE @db
TO DISK = @bak
WITH COPY_ONLY, COMPRESSION, INIT, STATS=10, CHECKSUM;
```

#### **Linux** (ruta ejemplo `/media/ssd/backups`)
```sql
DECLARE @db sysname = N'TU_DB_PROD';
DECLARE @ts varchar(20) = CONVERT(varchar(8), GETDATE(), 112) + '_' +
                          REPLACE(CONVERT(varchar(8), GETDATE(), 108), ':','');
DECLARE @bak nvarchar(400) = N'/media/ssd/backups/' + @db + N'_FULL_' + @ts + N'.bak';

BACKUP DATABASE @db
TO DISK = @bak
WITH COPY_ONLY, COMPRESSION, INIT, STATS=10, CHECKSUM;
```

💡 **Tip**: Si tu base está en modo **FULL** y necesitas un punto más cercano, haz también un **DIFFERENTIAL** o un **LOG BACKUP** al SSD.

---

## **2) Expulsar y trasladar el SSD**

- Expulsa el SSD de forma **segura**.  
- Llévalo a la otra PC (DESTINO) y copia el archivo `.bak` a una carpeta accesible para el servicio SQL.

**Rutas típicas**:

- Windows: `C:\Restore\`
- Linux: `/var/opt/mssql/backups/`

**Permisos**:

- **Windows**: otorga permisos de lectura a `NT SERVICE\MSSQLSERVER` o a la cuenta de servicio.
- **Linux**:
  ```bash
  chown mssql:mssql TU_DB_PROD_FULL_YYYYMMDD_HHMM.bak
  chmod 640 TU_DB_PROD_FULL_YYYYMMDD_HHMM.bak
  ```

---

## **3) En DESTINO (DEV): RESTORE con MOVE**

### **3.1 Verifica nombres lógicos de los archivos**
```sql
RESTORE FILELISTONLY
FROM DISK = N'C:\Restore\TU_DB_PROD_FULL_YYYYMMDD_HHMM.bak';
```

### **3.2 Restaura con nuevo nombre y rutas válidas**

#### **Windows**
```sql
RESTORE DATABASE [TU_DB_DEV]
FROM DISK = N'C:\Restore\TU_DB_PROD_FULL_YYYYMMDD_HHMM.bak'
WITH MOVE N'TU_DB_PROD'     TO N'D:\MSSQL\Data\TU_DB_DEV.mdf',
     MOVE N'TU_DB_PROD_log' TO N'D:\MSSQL\Logs\TU_DB_DEV.ldf',
     REPLACE, STATS=10, RECOVERY;
```

#### **Linux**
```sql
RESTORE DATABASE [TU_DB_DEV]
FROM DISK = N'/var/opt/mssql/backups/TU_DB_PROD_FULL_YYYYMMDD_HHMM.bak'
WITH MOVE N'TU_DB_PROD'     TO N'/var/opt/mssql/data/TU_DB_DEV.mdf',
     MOVE N'TU_DB_PROD_log' TO N'/var/opt/mssql/data/TU_DB_DEV.ldf',
     REPLACE, STATS=10, RECOVERY;
```

🔁 **Si también llevaste un diferencial o log**:

```sql
-- Después del FULL:
RESTORE DATABASE [TU_DB_DEV] WITH NORECOVERY;

RESTORE DATABASE [TU_DB_DEV]
FROM DISK = N'C:\Restore\TU_DB_PROD_DIFF_YYYYMMDD_HHMM.bak'
WITH RECOVERY, STATS=10;
-- (o RESTORE LOG para .trn si llevaste log backups)
```

---

## **4) Post-Restore recomendado en DEV**

### **4.1 Arreglar usuarios huérfanos (logins ↔ users)**
```sql
USE [TU_DB_DEV];
DECLARE @u sysname, @sql nvarchar(4000);
DECLARE c CURSOR FOR
  SELECT dp.name
  FROM sys.database_principals dp
  WHERE dp.type_desc='SQL_USER' AND dp.authentication_type_desc='INSTANCE';
OPEN c; FETCH NEXT FROM c INTO @u;
WHILE @@FETCH_STATUS=0
BEGIN
  SET @sql = N'IF EXISTS (SELECT 1 FROM sys.server_principals WHERE name=N''' + @u + N''')
              ALTER USER ' + QUOTENAME(@u) + N' WITH LOGIN=' + QUOTENAME(@u) + N';';
  EXEC (@sql);
  FETCH NEXT FROM c INTO @u;
END
CLOSE c; DEALLOCATE c;
```

### **4.2 Ajustes recomendados en DEV**
```sql
-- Cambiar propietario a sa (buena práctica)
ALTER AUTHORIZATION ON DATABASE::[TU_DB_DEV] TO [sa];

-- Compatibilidad con versión de SQL Server
ALTER DATABASE [TU_DB_DEV] SET COMPATIBILITY_LEVEL = 160;  -- SQL 2022

-- Reducir crecimiento de logs
ALTER DATABASE [TU_DB_DEV] SET RECOVERY SIMPLE;
```

*(Opcional)* Deshabilita jobs y triggers no necesarios en DEV.

### **4.3 Anonimizar datos sensibles (PII)**
```sql
UPDATE dbo.Users
SET Email = CONCAT('user+', CAST(UserId AS varchar(20)), '@example.dev'),
    Phone = NULL;
```

---

## **5) Validar que el clon quedó bien**

### **5.1 Integridad básica**
```sql
DBCC CHECKDB ([TU_DB_DEV]) WITH NO_INFOMSGS, ALL_ERRORMSGS;
```

### **5.2 Conteo de filas por tabla**
```sql
SELECT t.name, SUM(p.rows) AS rows_count
FROM sys.tables t
JOIN sys.partitions p ON t.object_id=p.object_id AND p.index_id IN (0,1)
GROUP BY t.name
ORDER BY rows_count DESC;
```

### **5.3 Smoke Tests**
- Ejecutar consultas clave.  
- Validar SPs, vistas y funciones críticas.

---

## **Alternativas**

| Método         | Velocidad | Incluye Esquema | Incluye Datos | Ideal Para |
|---------------|-----------|-----------------|---------------|------------|
| **Backup/Restore** | ⭐⭐⭐⭐ | ✅ | ✅ | Réplicas completas |
| **Detach/Attach** | ⭐⭐⭐⭐ | ✅ | ✅ | Bases grandes (requiere downtime) |
| **BACPAC**        | ⭐⭐ | ✅ | ✅ | Migraciones entre versiones |
| **BCP**           | ⭐ | Parcial | ✅ | Migrar solo tablas específicas |

---

## **Checklist Enterprise ✅**

- `BACKUP ... WITH COPY_ONLY, COMPRESSION, CHECKSUM`
- Copiar el `.bak` al SSD y **protegerlo** (cifrado recomendado).
- `RESTORE FILELISTONLY → RESTORE ... WITH MOVE`
- Fix de logins, owner, compatibilidad y `RECOVERY SIMPLE`
- Validar integridad (`CHECKDB`, conteos)
- Anonimizar datos si aplica
- Documentar comandos en tu repo

---
