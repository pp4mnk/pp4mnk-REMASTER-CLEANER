# PP4MNK Remaster Cleaner 3.0
**Public Distribution / Smart Cleaning Edition** · 20 December 2026  
For TrixiePup64 XFCE_FUSILLI · Author: **PP4MNK** · GPL-3.0-only

[English](#english) | [Español](#español)

## English

### What is new in 3.0?
Remaster Cleaner is a safe companion to the original Puppy Linux RemasterPup2.
Opening the main application now starts RemasterPup2 automatically if it is not
already running. The redundant **Launch/Start RemasterPup2** button is gone.
If RemasterPup2 is already running, Cleaner attaches to the existing workflow
without starting another instance. It does not patch the original script.
The existing `pp4mnk-remasterpup2` command remains a compatibility alias;
`pp4mnk-remaster-cleaner --standalone` opens only the Cleaner.

The Smart Remaster 1.0 cleaning approach has been adapted to the two safe
RemasterPup2 staging directories, rather than copying the full-ISO engine.

| Area | Smart cleaning |
|---|---|
| Browsers | Known profiles, histories, cookies, logins, caches; additional Vivaldi, LibreWolf, Waterfox, Falkon and FlashPeak profiles |
| Portable applications | Detect private profile trees using browser database markers; optionally remove detected data inside staged root, not the program launcher or binary |
| Credentials | SSH, GPG, cloud, Kubernetes, password stores, remote connections, token/credential filenames and key archives |
| Personal files | Common English/Spanish folders, downloads, documents, media and backups; explicitly opt in |
| Histories | Shell, SQL, Python, Vim, recent-file lists, X session authentication/cache |
| Network | Individual NetworkManager profiles; optional WireGuard, OpenVPN, iwd, legacy Wi-Fi, PPP and other detected settings |
| System | Optional individual staged system credential files and SSH host keys; review-only account and machine identity files |
| Audit | Expanded private-path and token-pattern checks in small selected config files; values omitted from reports |

Known browser profiles, caches, histories, credentials and NetworkManager profiles
are selected by default. Heuristic portable profiles, loose personal documents,
additional connection profiles and system credentials are **opt-in**. Use
**Clear selection** to uncheck everything before choosing specific items.
Whole browser profiles contain bookmarks, extensions and preferences; review
the selections carefully. Some network/SSH/VPN functions may later need configuration.

### Installation

1. Close Cleaner and finish or cancel any running remaster normally.
2. Uninstall Remaster Cleaner 2.0 through Puppy Package Manager (PPM) before
   installing 3.0. This avoids shared-file ownership conflicts.
3. Install `pp4mnk-remaster-cleaner-3.0.pet`.
4. Launch **PP4MNK Remaster Cleaner 3.0** from the System menu.

Requirements: Python >=3.11, Python GI, GTK3, RemasterPup2.
For image audit: unsquashfs (squashfs-tools), isoinfo (genisoimage).
No dependencies, upstream scripts, GRUB, startup services or SAVE changes are
performed automatically by Cleaner. Install missing dependencies before remastering.

### Workflow

1. Keep a backup of the original SAVE; boot normally, save intended changes,
   close browsers and applications.
2. Open Cleaner; it starts original RemasterPup2 (unless already running).
3. Select Clone if appropriate. Wait until the original program explicitly
   pauses at the review of `/tmp/root`.
4. Select `/tmp/root` in Cleaner. Confirm the paused review dialog, Analyze,
   inspect the candidate list and select only desired files. Clean selected
   and confirm. Review removed/blocked results.
5. Return to RemasterPup2 and continue. If it requests `/tmp/etc` review,
   repeat the process with that stage.
6. Audit the build directory and then the resulting ISO; resolve findings.
   Test boot with `pfix=ram` and check desktop, applications and networking.

### Protection and scope

Cleaner writes only to the two RemasterPup2 temporary copies after explicit
analysis and confirmation. It checks the original process, stage identity,
root ownership, mounts, symlink ancestors, hardlinks, file type and candidate
metadata; the verified Puppy alias `/tmp -> /initrd/mnt/tmpfs/tmp` is supported.
Protected desktop settings include XFCE, Fusilli, Plank, Picom, Conky, Thunar,
GTK, ROX, menus, themes, icons, startup and package databases. Missing desktop
settings are not copied from the live system. Dynamic discovery is bounded
and reports incomplete scanning. Blocked entries were not successfully cleaned.
The original SAVE and active portable applications are not deletion targets.

**Important:** Full Smart Remaster builds an independent filesystem copy from
which it can clean /opt, /home and restore base identity. Remaster Cleaner
cannot safely do that in the native two-stage workflow. Active /opt, /home/spot
and /root/spot are only inventoried. If private portable data is still in the
final SFS, correct an independent copy and re-audit or use Smart Remaster.
Account databases (/etc/shadow, passwd, gshadow), fstab, hostname, machine-id
and core boot/device configuration remain review-only. Do not remove them
without a trusted base configuration and a verified boot test.

### Read-only audit

Open **Audit ISO/SFS** in Cleaner, or use:
```sh
pp4mnk-remaster-audit /mnt/home/new.iso --work-dir /mnt/home --lang en
pp4mnk-remaster-audit /mnt/home/puppylivecdbuild --lang en
pp4mnk-remaster-audit /mnt/home/puppy_trixie64.sfs --lang en
```
Exit status: 0 no known matches (not certified), 1 findings, 2 incomplete/error.
ISO ISO9660/Rock Ridge inventory and each SFS are audited read-only; the ISO
tool uses a separate temporary workspace. Choose disk space at least the ISO
size + 64 MiB free. SHA-256 for ISO/SFS and private reports (0600) are available.
Reports may expose filenames; keep private. No automatic SFS rewrite or ISO
creation is part of Cleaner.

No heuristic audit can certify absence of personal data. Selected text limits,
nested archives, databases, encrypted/renamed data, initrd, alternate/hybrid ISO
views and unknown secrets remain limitations. Review warnings, keep a backup,
and never run two remasters or modify the staging tree concurrently. Do not audit
unknown/untrusted images as root.

### Attribution

Created by **PP4MNK**. Please retain the project name and attribution in
redistributions and derivative works and contact PP4MNK to discuss commercial
applications. This request does not limit the rights granted by GPL-3.0-only.
See COPYING. Source and test report accompany the PET.

## Español

### Novedades de la versión 3.0

Remaster Cleaner es el complemento seguro del RemasterPup2 original. Ahora
**arranca RemasterPup2 automáticamente** al abrir el programa, si no está
ya ejecutándose. Se ha eliminado el botón redundante **Start RemasterPup2**.
Si el remaster ya está en marcha, abre únicamente el limpiador. Se conserva
el comando `pp4mnk-remasterpup2` como alias compatible y el modo sin inicio
automático: `pp4mnk-remaster-cleaner --standalone`.

Se han incorporado las funciones de limpieza de Smart Remaster 1.0 que pueden
utilizarse de forma segura en las dos copias temporales de RemasterPup2.

- **Navegadores:** perfiles completos conocidos, cookies, sesiones, contraseñas,
  cachés e historiales; ampliada la detección de navegadores.
- **Portables:** detección heurística de perfiles privados en la copia de root,
  identificados mediante bases de datos del navegador; eliminación opcional
  de datos, no de los lanzadores o binarios.
- **Credenciales y privacidad:** SSH, GPG, nube, Kubernetes, gestores de
  contraseñas, conexiones remotas, claves y archivos de tokens.
- **Archivos personales:** carpetas en español e inglés, descargas, fotos,
  vídeos, documentos, música y copias de seguridad; selección voluntaria.
- **Historiales:** terminal, Python, SQL, Vim, documentos recientes y datos de
  sesión X.
- **Red:** conexiones individuales de NetworkManager y opciones adicionales
  para WireGuard, OpenVPN, iwd, Wi-Fi y PPP; sin borrar directorios esenciales.
- **Sistema:** archivos individuales de credenciales y claves SSH de máquina
  opcionales; cuentas e identidad del equipo se mantienen como solo revisión.
- **Auditoría mejorada:** más rutas privadas y patrones de tokens en textos
  seleccionados; los valores secretos no se muestran.
- **Desmarcar todo:** facilita seleccionar únicamente lo que desees limpiar.

Los perfiles completos conocidos (incluidos marcadores y preferencias),
cachés, historiales, credenciales conocidas y conexiones NetworkManager
aparecen marcados por defecto. Los perfiles portables heurísticos, archivos
personales, redes adicionales y credenciales del sistema requieren selección
expresa. Revisa antes de confirmar.

### Instalación

1. Cierra Cleaner y termina o cancela normalmente cualquier remaster activo.
2. Desinstala la versión 2.0 desde PPM para evitar conflictos entre paquetes.
3. Instala `pp4mnk-remaster-cleaner-3.0.pet`.
4. Abre **PP4MNK Limpiador de remaster 3.0** desde el menú Sistema.

Dependencias: Python >=3.11, python3-gi, gir1.2-gtk-3.0, GTK3 y RemasterPup2.
Auditoría: unsquashfs (squashfs-tools), isoinfo (genisoimage).
No se instalan dependencias automáticamente ni se modifica el remasterizador
original, GRUB o servicios. Instálalas antes del remaster si faltan.

### Uso

1. Conserva copia del SAVE original; arranca normalmente, guarda los cambios
   que quieras incluir y cierra las aplicaciones.
2. Abre Remaster Cleaner 3.0. RemasterPup2 se iniciará automáticamente.
3. Pulsa Clone si procede. Espera al diálogo explícito de revisión de `/tmp/root`.
4. En Cleaner selecciona `/tmp/root`, confirma que está detenido en ese diálogo,
   analiza, revisa la selección, pulsa Limpiar selección y confirma.
5. Revisa el informe de resultados: los bloqueados no están limpiados. Regresa a
   RemasterPup2 y continúa. Repite con `/tmp/etc` si solicita esa fase.
6. Audita el directorio de construcción y la ISO terminada. Corrige incidencias,
   arranca con `pfix=ram` y verifica escritorio, programas y red.

### Protección y alcance

Solo se escribe en las copias temporales de RemasterPup2 tras analizar y
confirmar expresamente. Se comprueba proceso, propietario, identidad de la
copia, montajes, enlaces simbólicos, enlaces duros, tipo de archivo y cambios
desde el análisis. Se admite el alias verificado de Puppy
`/tmp -> /initrd/mnt/tmpfs/tmp`. Se preservan las configuraciones existentes de
XFCE, Fusilli, Plank, Conky, Thunar, Picom, GTK, ROX, iconos, temas, menús,
autoarranque y bases de paquetes. No se copian ajustes ausentes desde el sistema
activo. El análisis Smart está limitado en profundidad y entradas; informa si
no se completa.

**Límite importante:** Smart Remaster crea una copia independiente de todo el
sistema; Cleaner trabaja con las fases /tmp/root y /tmp/etc. Los perfiles en
/opt, /home/spot y /root/spot activos se detectan en modo lectura, no se borran.
Los datos que queden en el SFS deben corregirse en una copia independiente y
auditarse de nuevo, o utilizar Smart Remaster. Shadow, passwd, gshadow, fstab,
hostname, machine-id y configuración esencial son solo revisión: no se
reescriben automáticamente. No se modifica el SAVE original.

### Auditoría de distribución

Botón **Auditar ISO/SFS** o ejecuta:
```sh
pp4mnk-remaster-audit /mnt/home/nueva.iso --work-dir /mnt/home --lang es
pp4mnk-remaster-audit /mnt/home/puppylivecdbuild --lang es
pp4mnk-remaster-audit /mnt/home/puppy_trixie64.sfs --lang es
```
Estados: 0 sin coincidencias conocidas (no certificado); 1 incidencias;
2 incompleto/error. Se audita en modo lectura, usando inventario ISO9660/Rock
Ridge y extracción temporal independiente de cada SFS. El disco temporal
debe disponer de al menos tamaño de ISO + 64 MiB libres. SHA-256 de ISO/SFS,
informes privados 0600; pueden revelar nombres, no valores detectados.
No reescribe ISO/SFS automáticamente.

Un informe sin coincidencias no garantiza ausencia de datos privados. No se
analizan exhaustivamente archivos anidados, initrd, bases de datos, datos
cifrados, archivos renombrados y vistas alternativas de ISO híbrida. No
ejecutes remasters simultáneos, no modifiques la copia durante la limpieza ni
audites imágenes desconocidas como root. Conserva SAVE y verifica la ISO.

### Autoría y licencia

Creado por **PP4MNK**. Se solicita conservar el nombre del proyecto y
reconocer la autoría en redistribuciones y derivados. Si contemplas aplicaciones
comerciales, contacta con PP4MNK para tratarlo, sin restringir los derechos
otorgados por la licencia GPL-3.0-only. Véase COPYING.

### Comprobaciones

Consulta el informe de pruebas incluido con la entrega. Las verificaciones
automatizadas se realizan con copias temporales; no sustituyen la validación
real en TrixiePup64 XFCE_FUSILLI.
