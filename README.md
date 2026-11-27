# Guía de Migración de Odoo CE con OpenUpgrade

Este repositorio contiene el procedimiento paso a paso para migrar bases de datos de **Odoo Community Edition (CE)** entre versiones mayores utilizando **OpenUpgrade (OCA)**, junto con el registro de incidencias y soluciones encontradas durante el proceso.

> ⚠️ **Regla de oro:** OpenUpgrade migra **únicamente de una versión mayor a la siguiente** (`16.0 -> 17.0 -> 18.0`). No se pueden saltar versiones directamente.

---

## 📋 Requisitos Previos

1. **Cobertura:** Verifica que los módulos estándar instalados estén soportados en la matriz de cobertura de [OpenUpgrade (OCA)](https://github.io).
2. **Módulos propios y de terceros:** Deben estar migrados previamente al código de la versión destino (revisa también los repositorios de la [Odoo Community Association en GitHub](https://github.com)).
3. **Arquitectura:** Desde Odoo 14.0+, OpenUpgrade funciona mediante dos módulos (`openupgrade_framework` y `openupgrade_scripts`) alojados en el repositorio oficial [OCA/OpenUpgrade](https://github.com/OpenUpgrade) sobre el código oficial de Odoo destino.


---

## 🚀 Paso a Paso de la Migración

### Paso 1: Descargar código y dependencias

```bash
# Clonar OpenUpgrade en la rama de la versión DESTINO (ej. 17.0)
git clone https://github.com --branch 17.0 --depth 1 /ruta/a/openupgrade

# Instalar librería auxiliar en el entorno virtual
pip install openupgradelib
```

### Paso 2: Respaldo y restauración de pruebas

**Nunca** ejecutes la migración sobre producción. Trabaja siempre sobre una copia restaurada:

```bash
# 1. Volcado de origen
pg_dump -U odoo -Fc -f backup_origen.dump nombre_bd_origen

# 2. Restauración en BD de pruebas
createdb -U odoo nombre_bd_migracion
pg_restore -U odoo -d nombre_bd_migracion backup_origen.dump

# 3. Copia del filestore
cp -r /ruta/filestore/nombre_bd_origen /ruta/filestore/nombre_bd_migracion
```

### Paso 3: Configuración (`odoo.conf`)

Añade las rutas de OpenUpgrade en tu archivo de configuración:

```ini
[options]
addons_path = /ruta/odoo/addons,/ruta/a/openupgrade,/ruta/tus/modulos_custom
upgrade_path = /ruta/a/openupgrade/openupgrade_scripts/scripts
```

*(Opcional)* Variables de entorno para migraciones encadenadas o módulos renombrados/fusionados:
```bash
export OPENUPGRADE_TARGET_VERSION=18.0
export OPENUPGRADE_RENAMED_MODULES='{"modulo_antiguo": "modulo_nuevo"}'
export OPENUPGRADE_MERGED_MODULES='{"modulo_viejo": "base"}'
```

### Paso 4: Ejecución y ciclo de depuración

Lanza el servidor de la versión destino con los parámetros de actualización:

```bash
./odoo-bin -c /ruta/a/odoo.conf \
  -d nombre_bd_migracion \
  --update all \
  --stop-after-init \
  --load=base,web,openupgrade_framework \
  --logfile=/var/log/odoo/migracion.log
```

**Ciclo *Trial & Error*:**
1. Analiza el log en `/var/log/odoo/migracion.log`.
2. Si ocurre un error, **no relances sobre la BD corrupta**.
3. Documenta el error en la carpeta `/troubleshooting`, aplica el *fix* en origen (o en los scripts) y vuelve a restaurar desde el **Paso 2**.

---

## ✅ Post-Migración

1. Arranca Odoo de forma normal (**sin** `--update all` ni `openupgrade_framework`).
2. Revisa vistas, informes QWeb/PDF, asientos contables, inventario y acciones planificadas (`ir.cron`).
3. Desinstala módulos obsoletos si corresponde.

---

## 🐛 Registro de Problemas Encontrados (Troubleshooting)

Resumen de incidencias reales encontradas durante este proyecto de migración y su solución:

| ID | Salto | Módulo / Área | Descripción breve del error | Solución aplicada | Detalle |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **#001** | `16 -> 17` | `account` | *Ejemplo: Error de restricción NOT NULL en campo X* | *Limpieza SQL previa en origen* | [Ver ficha](troubleshooting/001-ejemplo-error.md) |
| **#002** | `16 -> 17` | `ir.ui.view` | *Ejemplo: Vista heredada falla por XPath obsoleto* | *Actualización de XPath en módulo custom* | [Ver ficha](troubleshooting/002-vista-xpath.md) |

> 💡 Para añadir un nuevo error, copia `troubleshooting/_TEMPLATE.md`, complétalo y añádelo a esta tabla.

---

## 📚 Referencias

* [Documentación oficial de OpenUpgrade](https://oca.github.io/OpenUpgrade/)
* [Repositorio oficial OCA/OpenUpgrade](https://github.com/OCA/OpenUpgrade)

