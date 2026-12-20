# PP4MNK Remaster Cleaner 3.0
**User Manual / Manual de usuario**

Smart Cleaning Edition · TrixiePup64 XFCE_FUSILLI · 20 December 2026  
Author / Autor: **PP4MNK** · GPL-3.0-only

[English](#english) | [Español](#español)

---

## English

### 1. Getting started

**Purpose.** Remaster Cleaner is a graphical companion to Puppy Linux's original RemasterPup2. It helps prepare a remastered distribution for sharing by identifying and removing selected private or unnecessary data from temporary remaster copies. RemasterPup2 remains responsible for creating the SFS and ISO.

**New in 3.0:** RemasterPup2 starts automatically when Cleaner opens, unless already detected as running. There is no separate Start RemasterPup2 button. The expanded Smart cleaning rules and the read-only ISO/SFS auditor help protect privacy while retaining the customised desktop.

#### Before installing

- Back up your original SAVE file or folder to another safe location. Keep a working copy of the previous ISO.
- Finish or cancel any running remaster normally. Close Cleaner 2.0 and uninstall it through Puppy Package Manager (PPM).
- Install the new package, `pp4mnk-remaster-cleaner-3.0.pet`, by opening it in Puppy Linux and accepting the PPM installation.
- Requirements: Python 3.11 or newer, PyGObject / python3-gi, GTK3 and a working RemasterPup2. The audit additionally needs unsquashfs (squashfs-tools) and isoinfo (genisoimage) for SFS/ISO inspection. Check for these tools and install missing dependencies through the package manager before remastering.

#### Start the application

Open **PP4MNK Remaster Cleaner 3.0** from the System menu, or run:

```sh
pp4mnk-remaster-cleaner
```

The previous `pp4mnk-remasterpup2` command remains a compatibility alias. If you want to open Cleaner without starting RemasterPup2:

```sh
pp4mnk-remaster-cleaner --standalone
```

**Difference from Smart Remaster:** Remaster Cleaner does not request the original ISO itself; the upstream RemasterPup2 controls its own source requirements. Smart Remaster is an independent ISO builder and requires a matching, trusted original ISO for boot assets and clean base defaults.

**Important:** standalone mode does not bypass safety checks. Cleaning still requires the live RemasterPup2 review stage. Never launch two remasters simultaneously.

#### Before each remaster

Save only system changes you intend to include. Close browsers, mail clients and other applications that might write files during the process. Do not copy sensitive material into the original operating system just to test the cleaner.

<!-- page -->

### 2. Main window and normal workflow

The Cleaner window contains the stage selector, action buttons, a confirmation checkbox, a list of candidates and a read-only report. Change English/Español with the language selector (changing it resets the current analysis).

- **Stage selector:** `/tmp/root` for the user's temporary home copy; `/tmp/etc` for the temporary system configuration.
- **Analyze:** lists candidates without writing to the copy.
- **Clean selected:** deletes checked, removable entries after a second confirmation.
- **Clear selection:** unchecks all entries so you can select only what you want.
- **Save report:** writes the current text report to a private temporary file and displays its path.
- **Audit ISO/SFS:** opens the independent read-only privacy auditor.

#### Phase A — temporary root

1. Open Cleaner; RemasterPup2 starts automatically if not already running. In RemasterPup2 choose Clone if that is the desired workflow and proceed with its normal options.
2. **Wait until RemasterPup2 explicitly pauses and asks you to review /tmp/root.** Keep that dialog open; do not click OK or continue yet.
3. Switch to Cleaner, select `/tmp/root` and tick the checkbox confirming that RemasterPup2 is paused at this directory review.
4. Click **Analyze**. Read the report, including detected private files, blocked items, preserved settings and external portable profiles. A preselected item can be unchecked.
5. Click **Clean selected**, read the number of items and target directory in the confirmation, and confirm only if correct. Deletion in the temporary copy cannot be undone by Cleaner.
6. Review the results before continuing. Save the report if needed. If you need a further cleaning pass, confirm the paused stage again and re-analyze. Return to the still-paused RemasterPup2 dialog when satisfied.

#### Phase B — temporary etc

If RemasterPup2 pauses for `/tmp/etc`, select that stage and repeat confirmation, analysis, selection, cleaning and report review. If the original workflow never offers this stage, don't create a substitute directory or clean the live /etc.

Continue in RemasterPup2 only after finishing the cleanup. Follow its own instructions to generate the remaster and ISO.

<!-- page -->

### 3. Choose what to clean

**Always review preselected entries.** The default selection is intended for public distribution, not a byte-for-byte personal backup.

#### Temporary root (/tmp/root)

- **Preselected where removable:** known browser profiles, caches, histories, common credential directories, recent-file lists and other specifically recognised private data. Removing an entire browser profile can also remove its bookmarks, extensions, preferences, sessions and passwords from the new remaster.
- **Optional:** heuristic portable profile trees, discovered database/credential files, personal documents and common personal directories (including English and Spanish names). Inspect these selections to avoid removing content you intentionally wish to distribute.
- **Protected:** existing XFCE, Fusilli, Plank, Picom, Conky, Thunar, GTK/ROX settings, menus, themes, icons, startup items and package databases covered by the protection rules. Cleaner does not copy missing settings from the active system.
- **Program files:** do not select a whole portable application just to remove its user data. The heuristic recognises certain profile markers and avoids known program markers, but review any matched directory carefully.

#### Temporary etc (/tmp/etc)

- **Preselected where removable:** individual NetworkManager connection profiles. The containing directories are preserved; the new ISO may need Wi-Fi configuration again.
- **Optional:** individual recognised WireGuard, OpenVPN, iwd, legacy Wi-Fi/PPP and additional network credential files; individual system credential files and SSH host keys. Removing these may require setting up the relevant service again.
- **Review only:** critical account databases (passwd, shadow and gshadow), fstab, machine-id, hostname, core boot/device configuration and protected directories. They are not automatically rewritten. Review them separately against a trusted base system.

#### What about portable programs in /opt?

The native RemasterPup2 workflow provides only two cleaning targets. Possible private profiles outside them, including active /opt, /home/spot and /root/spot, are reported in a bounded read-only search. They are **not deleted** by Cleaner.

If the final SFS still has private portable data, correct an independent copy and re-audit, or use PP4MNK Smart Remaster with its separate staged-filesystem workflow. Do not manually delete your live profile as a shortcut.

#### Understand the results

**REMOVED** means that entry was deleted in the temporary copy. **BLOCKED** means removal was refused or failed; do not assume the item is clean. A partial failure can leave content behind. Missing or unmatched paths and scan limits are not proof of privacy.

<!-- page -->

### 4. Audit the build and finished ISO

An audit is a read-only inspection, not another cleanup. It can identify known private paths, selected text credential patterns, possible SAVE files and other review items. It does not repair or rebuild an ISO/SFS.

#### Use the graphical auditor

1. Click **Audit ISO/SFS** in Cleaner.
2. Choose **Folder** for the specific RemasterPup2 build directory (for example, puppylivecdbuild), or **File** for a finished .iso or .sfs file.
3. Choose **Temporary workspace** on a disk with ample free space. For ISO extraction allow at least the ISO size plus 64 MiB free. Prefer a data partition instead of RAM-backed /tmp when space is limited.
4. Click **Audit** and wait for the results. During an ISO audit the tool examines the ISO9660/Rock Ridge inventory and extracts SFS files one at a time into a separate temporary workspace.
5. Review the report and use **Save report** if needed. A report contains paths and findings, not matched secret values, but paths can themselves be sensitive. Store it privately.

#### Interpret audit status

- **No matches; not certified (exit 0):** no known matches in the completed checks. This is not a privacy certificate.
- **Review required (exit 1):** inspect findings and resolve genuine private content before publication.
- **Incomplete (exit 2):** missing dependency, scan limit, read failure or another error. Do not treat this result as a completed audit.

#### Terminal alternatives

Adjust these example paths to your actual build/output location:

```sh
pp4mnk-remaster-audit /mnt/home/new.iso --work-dir /mnt/home --lang en
pp4mnk-remaster-audit /mnt/home/puppylivecdbuild --lang en
pp4mnk-remaster-audit /mnt/home/puppy_trixie64.sfs --lang en
```

The audit reports SHA-256 for an inspected ISO or SFS. For a final ISO you may also independently verify it:

```sh
sha256sum /mnt/home/new.iso
```

**Limitations:** the audit checks selected patterns and bounded text, not every embedded secret, renamed/encrypted file, archive, database, initrd or alternate hybrid ISO view. Only audit your own trusted images; do not inspect unknown images as root.

<!-- page -->

### 5. Troubleshooting and publication checklist

#### Common problems

- **RemasterPup2 not found:** run `command -v remasterpup2`. Confirm that the original Puppy program is installed and accessible. Do not replace it with an unrelated script.
- **Analyze refused / no remaster running:** ensure RemasterPup2 is actually running, paused at the correct review dialog and the selected temporary copy exists. Check the confirmation box only when this is true.
- **Stage replaced / changed candidate:** stop cleaning; keep the review dialog open. Analyze again. Do not edit the copy from another program during the scan or deletion.
- **Symbolic link, hardlink, mount or special file blocked:** Cleaner deliberately rejects unsafe or ambiguous targets. Do not bypass these checks or substitute the active system path.
- **No removable items selected:** select a removable row first or review the report.
- **Audit incomplete:** check `command -v unsquashfs` and `command -v isoinfo`, workspace free space and input integrity. Resolve the cause and restart the audit.
- **Graphical settings missing in the new ISO:** verify the settings were present in the staged copy; Cleaner preserves selected existing settings but does not restore absent files.

#### Before publishing the ISO

- [ ] Original SAVE backed up; no unresolved removal errors.
- [ ] Both review stages checked where offered.
- [ ] External portable profiles and remaining personal data reviewed.
- [ ] Build directory and finished ISO audited; findings manually resolved.
- [ ] Boot the new ISO cleanly using Puppy RAM/no-save mode (for example pfix=ram), preferably in a VM first. Ensure you are not loading your existing SAVE.
- [ ] Check XFCE/Fusilli, virtual desktops, menus, launchers, networking, audio and portable applications.
- [ ] Verify checksums; include only public documentation and files in the release. Never upload private audit reports or SAVE files.

#### Uninstallation, authorship and validation

Uninstall Cleaner using PPM, after finishing or cancelling the remaster. No original RemasterPup2 patch needs restoring. A deleted temporary item has no Undo button; rebuild the stage from the backed-up original if necessary.

Created by **PP4MNK**; GPL-3.0-only. Please retain attribution in redistributions, and contact PP4MNK to discuss commercial applications without restricting the rights granted by the GPL.

**Validation status:** 33 cleaner tests and 18 audit tests passed (51 total), using temporary fixtures and simulated audit inputs. Actual GTK display, installation on Puppy, a complete live remaster and boot of a newly built ISO are still pending independent confirmation.

---

<!-- page -->

## Español

### 1. Primeros pasos

**Finalidad.** Remaster Cleaner es un complemento gráfico del RemasterPup2 original de Puppy Linux. Ayuda a preparar una distribución remasterizada para compartir, identificando y eliminando datos privados o innecesarios seleccionados en las copias temporales. RemasterPup2 sigue encargándose de generar el SFS y la ISO.

**Novedad de la versión 3.0:** RemasterPup2 se inicia automáticamente al abrir Cleaner, salvo que se detecte que ya está ejecutándose. Ya no hay un botón independiente Start RemasterPup2. Las reglas Smart ampliadas y el auditor ISO/SFS de solo lectura ayudan a proteger la privacidad sin perder el escritorio personalizado.

#### Antes de instalar

- Guarda una copia de seguridad de tu SAVE original (archivo o carpeta) en una ubicación segura. Conserva una ISO anterior que funcione.
- Finaliza o cancela normalmente cualquier remaster en marcha. Cierra Cleaner 2.0 y desinstálalo mediante Puppy Package Manager (PPM).
- Instala el nuevo paquete `pp4mnk-remaster-cleaner-3.0.pet` abriéndolo en Puppy Linux y aceptando la instalación por PPM.
- Requisitos: Python 3.11 o superior, PyGObject / python3-gi, GTK3 y RemasterPup2 operativo. La auditoría requiere además unsquashfs (squashfs-tools) e isoinfo (genisoimage) para inspeccionar SFS/ISO. Comprueba estas dependencias e instala las que falten antes de remasterizar.

#### Inicio de la aplicación

Abre **PP4MNK Limpiador de remaster 3.0** desde el menú Sistema, o ejecuta:

```sh
pp4mnk-remaster-cleaner
```

El comando anterior `pp4mnk-remasterpup2` sigue disponible como alias compatible. Si quieres abrir Cleaner sin iniciar RemasterPup2:

```sh
pp4mnk-remaster-cleaner --standalone
```

**Diferencia con Smart Remaster:** Remaster Cleaner no solicita por sí mismo la ISO original; RemasterPup2 gestiona sus propios requisitos de origen. Smart Remaster genera una ISO de forma independiente y requiere una ISO original de confianza, compatible con el sistema, para obtener los recursos de arranque y los valores de una base limpia.

**Importante:** el modo independiente no evita las comprobaciones de seguridad. La limpieza sigue requiriendo la fase de revisión de RemasterPup2. No ejecutes dos remasters simultáneamente.

#### Antes de cada remaster

Guarda únicamente los cambios del sistema que quieras incorporar. Cierra navegadores, clientes de correo y otros programas que puedan escribir archivos durante el proceso. No copies información confidencial al sistema original solo para probar el limpiador.

<!-- page -->

### 2. Ventana principal y procedimiento habitual

La ventana contiene el selector de fase, los botones, la casilla de confirmación, la lista de candidatos y un informe de solo lectura. Puedes cambiar English/Español con el selector de idioma (al cambiarlo se reinicia el análisis actual).

- **Selector de fase:** `/tmp/root` para la copia temporal del usuario; `/tmp/etc` para la de configuración del sistema.
- **Analizar:** enumera candidatos sin escribir en la copia.
- **Limpiar selección:** elimina las entradas marcadas y eliminables tras confirmar de nuevo.
- **Desmarcar todo:** desmarca todas las entradas para elegir solo las deseadas.
- **Guardar informe:** guarda el texto actual en un archivo temporal privado y muestra su ruta.
- **Auditar ISO/SFS:** abre el auditor independiente de solo lectura.

#### Fase A — copia temporal de root

1. Abre Cleaner; RemasterPup2 arranca automáticamente si no está en marcha. En RemasterPup2 elige Clone si es la modalidad deseada y sigue sus opciones habituales.
2. **Espera hasta que RemasterPup2 se detenga explícitamente y solicite revisar /tmp/root.** Mantén abierto ese diálogo; todavía no pulses Aceptar ni continúes.
3. Vuelve a Cleaner, selecciona `/tmp/root` y marca la casilla que confirma que RemasterPup2 está detenido en el diálogo de revisión de ese directorio.
4. Pulsa **Analizar**. Lee el informe, incluyendo los datos privados detectados, bloqueos, ajustes preservados y perfiles portables externos. Puedes desmarcar los candidatos preseleccionados.
5. Pulsa **Limpiar selección**, comprueba el número de elementos y el directorio de destino indicado, y confirma solo si es correcto. Cleaner no permite deshacer el borrado en la copia temporal.
6. Revisa los resultados antes de continuar. Guarda el informe si lo necesitas. Si necesitas otra pasada, confirma de nuevo la fase detenida y analiza. Cuando termines, vuelve al diálogo de RemasterPup2.

#### Fase B — copia temporal de etc

Si RemasterPup2 se detiene para revisar `/tmp/etc`, elige esa fase y repite la confirmación, el análisis, la selección, la limpieza y la revisión del informe. Si el remasterizador no ofrece esta fase, no crees una carpeta sustituta ni limpies el /etc activo.

Continúa en RemasterPup2 únicamente después de terminar la limpieza. Sigue sus instrucciones para generar el remaster y la ISO.

<!-- page -->

### 3. Qué elementos debes limpiar

**Revisa siempre las opciones preseleccionadas.** La selección inicial está pensada para distribución pública, no para realizar una copia personal idéntica.

#### Copia temporal de root (/tmp/root)

- **Preseleccionados si se pueden eliminar:** perfiles de navegadores conocidos, cachés, historiales, directorios de credenciales habituales, archivos recientes y otros datos privados reconocidos. Quitar un perfil completo puede eliminar también sus marcadores, extensiones, preferencias, sesiones y contraseñas de la nueva distribución.
- **Opcionales:** perfiles portables detectados mediante reglas heurísticas, bases de datos o archivos de credenciales detectados, documentos y carpetas personales frecuentes (incluye nombres en inglés y español). Examina estos candidatos para no borrar contenido que quieras publicar expresamente.
- **Protegidos:** ajustes existentes de XFCE, Fusilli, Plank, Picom, Conky, Thunar, GTK/ROX, menús, temas, iconos, autoarranque y bases de paquetes cubiertos por las reglas. Cleaner no copia desde el sistema activo los ajustes que falten.
- **Archivos de programas:** no selecciones una aplicación portable completa para eliminar solo sus datos de usuario. La detección reconoce ciertos marcadores de perfil y evita marcadores de programas conocidos, pero revisa cada carpeta detectada.

#### Copia temporal de etc (/tmp/etc)

- **Preseleccionados si se pueden eliminar:** perfiles individuales de conexión de NetworkManager. Se conservan los directorios que los contienen; la nueva ISO puede requerir configurar de nuevo el Wi-Fi.
- **Opcionales:** archivos individuales reconocidos de WireGuard, OpenVPN, iwd, Wi-Fi/PPP antiguos, otras credenciales de red, credenciales del sistema y claves SSH de máquina. Su retirada puede exigir configurar nuevamente los servicios correspondientes.
- **Solo revisión:** bases de cuentas (passwd, shadow y gshadow), fstab, machine-id, hostname, configuración esencial de arranque/dispositivos y directorios protegidos. No se reescriben automáticamente. Revísalos por separado contra un sistema base de confianza.

#### ¿Qué ocurre con los portables en /opt?

El flujo nativo de RemasterPup2 solo ofrece dos destinos de limpieza. Los posibles perfiles privados externos, incluidos /opt, /home/spot y /root/spot activos, se notifican mediante una búsqueda limitada de solo lectura. Cleaner **no los borra**.

Si el SFS final contiene información privada de los portables, corrige una copia independiente y vuelve a auditarla, o usa PP4MNK Smart Remaster con su flujo de copia separada del sistema. No elimines manualmente tu perfil activo como atajo.

#### Interpretación de resultados

**REMOVED** significa que la entrada se ha eliminado de la copia temporal. **BLOCKED** significa que la eliminación se ha rechazado o ha fallado; no des por limpio ese elemento. Un fallo parcial puede dejar contenido. Las rutas ausentes o no detectadas y los límites del análisis no garantizan la privacidad.

<!-- page -->

### 4. Auditoría del remaster y de la ISO final

La auditoría es una inspección de solo lectura, no otra limpieza. Puede detectar rutas privadas conocidas, patrones de credenciales en textos seleccionados, posibles archivos SAVE y otros elementos que revisar. No corrige ni reconstruye ISO/SFS.

#### Utilizar el auditor gráfico

1. Pulsa **Auditar ISO/SFS** en Cleaner.
2. Elige **Carpeta** para el directorio concreto de construcción de RemasterPup2 (por ejemplo, puppylivecdbuild), o **Archivo** para una .iso o un .sfs terminado.
3. Elige **Espacio temporal** en un disco con espacio libre suficiente. Para extraer los SFS de una ISO, reserva como mínimo el tamaño de la ISO más 64 MiB libres. Si hay poco espacio en /tmp (RAM), utiliza una partición de datos.
4. Pulsa **Auditar** y espera. Al auditar una ISO, se examina el inventario ISO9660/Rock Ridge y se extraen temporalmente los SFS uno a uno en un espacio de trabajo separado.
5. Revisa el informe y pulsa **Guardar informe** si lo necesitas. Contiene rutas e incidencias, no los valores secretos detectados, pero los nombres pueden ser confidenciales. Guárdalo de forma privada.

#### Interpretación del estado de auditoría

- **Sin coincidencias; no certificado (código 0):** no se han detectado coincidencias conocidas en las comprobaciones completadas. No es un certificado de privacidad.
- **Revisión necesaria (código 1):** examina las incidencias y elimina el contenido realmente privado antes de publicar.
- **Incompleto (código 2):** dependencia ausente, límite de análisis, error de lectura u otro fallo. No lo consideres una auditoría completada.

#### Alternativa desde terminal

Adapta estas rutas de ejemplo a la ubicación real de tus archivos:

```sh
pp4mnk-remaster-audit /mnt/home/nueva.iso --work-dir /mnt/home --lang es
pp4mnk-remaster-audit /mnt/home/puppylivecdbuild --lang es
pp4mnk-remaster-audit /mnt/home/puppy_trixie64.sfs --lang es
```

La auditoría informa del SHA-256 de una ISO o SFS examinados. También puedes comprobar independientemente la ISO final:

```sh
sha256sum /mnt/home/nueva.iso
```

**Limitaciones:** se comprueban patrones seleccionados y textos limitados, no todos los secretos incrustados, archivos renombrados o cifrados, comprimidos, bases de datos, initrd ni vistas alternativas de ISO híbrida. Audita solo imágenes propias y de confianza; no inspecciones imágenes desconocidas como root.

<!-- page -->

### 5. Solución de problemas y lista de publicación

#### Problemas habituales

- **No se encuentra RemasterPup2:** ejecuta `command -v remasterpup2`. Comprueba que el programa original de Puppy está instalado y accesible. No lo sustituyas por un script ajeno.
- **Análisis rechazado / remaster no detectado:** comprueba que RemasterPup2 está realmente ejecutándose, detenido en el diálogo correcto y que existe la copia temporal seleccionada. Marca la casilla de confirmación solo entonces.
- **Copia sustituida / candidato modificado:** detén la limpieza y deja abierto el diálogo de revisión. Analiza nuevamente. No modifiques la copia con otro programa mientras se analiza o elimina.
- **Enlace, montaje o archivo especial bloqueado:** se rechazan deliberadamente destinos ambiguos o inseguros. No evites esas comprobaciones ni uses rutas del sistema activo.
- **No hay elementos eliminables seleccionados:** selecciona al menos una fila que se pueda eliminar o revisa el informe.
- **Auditoría incompleta:** comprueba `command -v unsquashfs`, `command -v isoinfo`, el espacio temporal y la integridad de la imagen. Resuelve la causa y vuelve a auditar.
- **Faltan ajustes gráficos en la ISO nueva:** comprueba que existían en la copia temporal. Cleaner preserva ajustes existentes cubiertos por las reglas, pero no recupera los archivos que faltaban.

#### Antes de publicar la ISO

- [ ] SAVE original respaldado; sin errores de borrado sin resolver.
- [ ] Ambas fases de revisión comprobadas cuando se ofrecen.
- [ ] Perfiles portables externos y datos personales restantes revisados.
- [ ] Carpeta de construcción e ISO final auditadas; incidencias resueltas manualmente.
- [ ] Arranca la ISO nueva en modo RAM/sin SAVE (por ejemplo, pfix=ram), preferiblemente primero en una máquina virtual. Comprueba que no carga tu SAVE habitual.
- [ ] Verifica XFCE/Fusilli, escritorios virtuales, menús, lanzadores, red, sonido y programas portables.
- [ ] Verifica las sumas de comprobación; publica solo documentación y archivos públicos. Nunca subas informes privados ni el SAVE.

#### Desinstalación, autoría y validación

Desinstala Cleaner mediante PPM después de terminar o cancelar el remaster. No hay que restaurar parches al RemasterPup2 original. No existe un botón Deshacer para un elemento eliminado de la copia temporal: si es necesario, reconstruye la fase desde el original respaldado.

Creado por **PP4MNK**; GPL-3.0-only. Se solicita conservar la autoría en redistribuciones y contactar con PP4MNK para tratar aplicaciones comerciales, sin restringir los derechos otorgados por la GPL.

**Estado de validación:** 33 pruebas del limpiador y 18 del auditor superadas (51 en total), con copias temporales y entradas simuladas. Sigue pendiente confirmar la interfaz GTK real, instalación en Puppy, un remaster completo en vivo y arranque de la ISO resultante.
