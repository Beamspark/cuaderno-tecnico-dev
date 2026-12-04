[← Volver al Índice de PACs](./index.md)

---

# PAC 2 (RA4) - Administración de Sistemas Operativos Libres

---

### Pregunta 1
En Ubuntu, ¿qué función cumple el comando sudo?

<details class="quiz-option incorrect">
  <summary>A) Elimina la necesidad de permisos en los archivos.</summary>
  <div class="feedback">
    <div class="feedback-title">✗ Incorrecto</div>
    El sistema de permisos POSIX (lectura, escritura y ejecución) sigue plenamente vigente; <code>sudo</code> únicamente eleva los privilegios durante la ejecución puntual del comando autorizado.
  </div>
</details>

<details class="quiz-option correct">
  <summary>B) Permite ejecutar un comando con privilegios administrativos a un usuario autorizado.</summary>
  <div class="feedback">
    <div class="feedback-title">✓ ¡Exacto!</div>
    El comando <code>sudo</code> (<em>Superuser Do</em>) delega de forma controlada y auditada permisos de superusuario (<code>root</code>) para ejecutar una orden concreta a los usuarios o grupos (como <code>sudo</code> o <code>admin</code>) definidos en el archivo <code>/etc/sudoers</code>.
  </div>
</details>

<details class="quiz-option incorrect">
  <summary>C) Convierte permanentemente cualquier cuenta en root.</summary>
  <div class="feedback">
    <div class="feedback-title">✗ Incorrecto</div>
    La elevación es temporal y acotada al comando invocado (manteniendo un caché de credenciales durante unos minutos), sin modificar el UID ni el rol permanente de la cuenta del usuario.
  </div>
</details>

<details class="quiz-option incorrect">
  <summary>D) Inicia automáticamente una sesión gráfica como superusuario.</summary>
  <div class="feedback">
    <div class="feedback-title">✗ Incorrecto</div>
    Por seguridad, Ubuntu bloquea el inicio de sesión gráfico directo como <code>root</code> y desaconseja lanzar entornos gráficos completos mediante <code>sudo</code>.
  </div>
</details>

---

### Pregunta 2
¿Qué diferencia existe entre autenticación y autorización?

<details class="quiz-option incorrect">
  <summary>A) Ambas consisten únicamente en introducir una contraseña.</summary>
  <div class="feedback">
    <div class="feedback-title">✗ Incorrecto</div>
    Introducir una contraseña es solo un factor de <strong>autenticación</strong>; la autorización ocurre después y evalúa políticas, permisos y listas de control de acceso (ACL).
  </div>
</details>

<details class="quiz-option correct">
  <summary>B) La autenticación comprueba la identidad y la autorización determina las acciones permitidas.</summary>
  <div class="feedback">
    <div class="feedback-title">✓ ¡Exacto!</div>
    La <strong>autenticación (AuthN)</strong> verifica quién es el usuario (mediante contraseña, clave SSH o certificado), mientras que la <strong>autorización (AuthZ)</strong> comprueba qué recursos puede leer, modificar o ejecutar esa identidad ya validada.
  </div>
</details>

<details class="quiz-option incorrect">
  <summary>C) La autenticación concede permisos y la autorización comprueba la identidad.</summary>
  <div class="feedback">
    <div class="feedback-title">✗ Incorrecto</div>
    Invierte ambos conceptos del control de acceso: primero se valida la identidad (autenticación) y posteriormente se aplican los privilegios (autorización).
  </div>
</details>

<details class="quiz-option incorrect">
  <summary>D) La autenticación se aplica a archivos y la autorización solo al hardware.</summary>
  <div class="feedback">
    <div class="feedback-title">✗ Incorrecto</div>
    Ambos mecanismos operan de manera secuencial sobre usuarios, procesos, servicios y recursos del sistema operativo o de la red.
  </div>
</details>

---

### Pregunta 3
¿Qué significa que un servicio tenga el tipo de inicio «Deshabilitado»?

<details class="quiz-option correct">
  <summary>A) No puede iniciarse hasta que vuelva a habilitarse.</summary>
  <div class="feedback">
    <div class="feedback-title">✓ ¡Exacto!</div>
    En sistemas con <code>systemd</code>, un servicio en estado <code>disabled</code> (o bloqueado mediante <code>mask</code>) no se arranca automáticamente al iniciar el sistema; para que vuelva a integrarse en la secuencia de arranque es necesario habilitarlo previamente (<code>systemctl enable</code>).
  </div>
</details>

<details class="quiz-option incorrect">
  <summary>B) Está detenido, pero cualquier aplicación puede iniciarlo sin cambiar su configuración.</summary>
  <div class="feedback">
    <div class="feedback-title">✗ Incorrecto</div>
    Un servicio deshabilitado queda fuera de los objetivos de arranque (<em>targets</em>) y requiere intervención administrativa para reactivar su inicio automático.
  </div>
</details>

<details class="quiz-option incorrect">
  <summary>C) Se ha desinstalado y sus archivos han desaparecido.</summary>
  <div class="feedback">
    <div class="feedback-title">✗ Incorrecto</div>
    Deshabilitar un servicio conserva intactos sus binarios y ficheros de unidad (<code>.service</code>); la eliminación de paquetes corresponde al gestor <code>apt remove</code> o <code>apt purge</code>.
  </div>
</details>

<details class="quiz-option incorrect">
  <summary>D) Se iniciará automáticamente después del arranque.</summary>
  <div class="feedback">
    <div class="feedback-title">✗ Incorrecto</div>
    Esa conducta corresponde al estado <strong>Habilitado (<em>enabled</em>)</strong>, justo lo opuesto a deshabilitado.
  </div>
</details>

---

### Pregunta 4
Antes de detener un servicio, ¿por qué conviene consultar sus dependencias?

<details class="quiz-option incorrect">
  <summary>A) Porque sus dependencias indican el espacio libre del disco.</summary>
  <div class="feedback">
    <div class="feedback-title">✗ Incorrecto</div>
    El espacio disponible en los sistemas de archivos se consulta con herramientas como <code>df -h</code>, no mediante el árbol de dependencias de <code>systemd</code>.
  </div>
</details>

<details class="quiz-option incorrect">
  <summary>B) Porque todos los servicios tienen el mismo nombre.</summary>
  <div class="feedback">
    <div class="feedback-title">✗ Incorrecto</div>
    Cada unidad de servicio posee un identificador único (por ejemplo, <code>ssh.service</code> o <code>cups.service</code>).
  </div>
</details>

<details class="quiz-option incorrect">
  <summary>C) Porque detenerlo elimina automáticamente todas las cuentas.</summary>
  <div class="feedback">
    <div class="feedback-title">✗ Incorrecto</div>
    Parar un demonio detiene su proceso en ejecución, pero nunca borra usuarios del sistema definidos en <code>/etc/passwd</code>.
  </div>
</details>

<details class="quiz-option correct">
  <summary>D) Porque otros servicios pueden necesitarlo para funcionar.</summary>
  <div class="feedback">
    <div class="feedback-title">✓ ¡Exacto!</div>
    En <code>systemd</code>, las unidades mantienen relaciones de dependencia (<code>Requires</code>, <code>Wants</code>, <code>After</code>) que pueden consultarse con <code>systemctl list-dependencies</code>; detener un servicio crítico puede provocar la caída en cascada o el mal funcionamiento de otros servicios dependientes.
  </div>
</details>

---

### Pregunta 5
¿Qué función cumple el servicio CUPS en Ubuntu?

<details class="quiz-option incorrect">
  <summary>A) Gestionar el Registro de Windows.</summary>
  <div class="feedback">
    <div class="feedback-title">✗ Incorrecto</div>
    Ubuntu es un sistema operativo basado en Linux que almacena su configuración en archivos de texto plano bajo <code>/etc</code>, careciendo de Registro de Windows.
  </div>
</details>

<details class="quiz-option correct">
  <summary>B) Gestionar la impresión.</summary>
  <div class="feedback">
    <div class="feedback-title">✓ ¡Exacto!</div>
    <strong>CUPS (<em>Common Unix Printing System</em>)</strong> es el sistema modular de impresión estándar en Linux y sistemas tipo Unix; administra las colas de impresión, los controladores (PPD/IPP) y la comunicación con impresoras locales o en red (accesible también vía web en el puerto <code>631</code>).
  </div>
</details>

<details class="quiz-option incorrect">
  <summary>C) Organizar las particiones de arranque.</summary>
  <div class="feedback">
    <div class="feedback-title">✗ Incorrecto</div>
    El particionado y el arranque se gestionan mediante herramientas como <code>fdisk</code>, <code>parted</code> y el gestor de arranque <code>GRUB</code>.
  </div>
</details>

<details class="quiz-option incorrect">
  <summary>D) Crear cuentas de usuario.</summary>
  <div class="feedback">
    <div class="feedback-title">✗ Incorrecto</div>
    La creación y administración de usuarios se realiza con utilidades como <code>adduser</code>, <code>useradd</code> y <code>usermod</code>.
  </div>
</details>

---

### Pregunta 6
¿Qué comando permite consultar el estado del servicio de impresión CUPS en Ubuntu?

<details class="quiz-option incorrect">
  <summary>A) systemctl start cups</summary>
  <div class="feedback">
    <div class="feedback-title">✗ Incorrecto</div>
    El subcomando <code>start</code> arranca el servicio si se encuentra detenido, pero no muestra su informe de estado detallado.
  </div>
</details>

<details class="quiz-option incorrect">
  <summary>B) systemctl restart cups</summary>
  <div class="feedback">
    <div class="feedback-title">✗ Incorrecto</div>
    El subcomando <code>restart</code> detiene y vuelve a iniciar el servicio por completo, útil tras aplicar cambios de configuración.
  </div>
</details>

<details class="quiz-option incorrect">
  <summary>C) systemctl stop cups</summary>
  <div class="feedback">
    <div class="feedback-title">✗ Incorrecto</div>
    El subcomando <code>stop</code> finaliza la ejecución del demonio <code>cupsd</code> en la sesión actual.
  </div>
</details>

<details class="quiz-option correct">
  <summary>D) systemctl status cups</summary>
  <div class="feedback">
    <div class="feedback-title">✓ ¡Exacto!</div>
    <code>systemctl status cups</code> muestra si el servicio está activo (<code>active (running)</code>), su PID, el consumo de memoria, si está habilitado en el arranque y las últimas líneas de su registro de eventos (<em>journal</em>).
  </div>
</details>

---

### Pregunta 7
Un servicio de Ubuntu falla durante su funcionamiento. ¿Qué información conviene consultar para investigar la causa?

<details class="quiz-option incorrect">
  <summary>A) El tamaño del archivo</summary>
  <div class="feedback">
    <div class="feedback-title">✗ Incorrecto</div>
    Conocer cuántos bytes ocupa el binario ejecutable no aporta información sobre errores de ejecución, permisos o configuración.
  </div>
</details>

<details class="quiz-option correct">
  <summary>B) Los registros y eventos relacionados con el servicio.</summary>
  <div class="feedback">
    <div class="feedback-title">✓ ¡Exacto!</div>
    Los <strong>registros del sistema (<em>logs</em>)</strong> —consultables mediante <code>journalctl -u nombre_servicio</code> o en los archivos de <code>/var/log/</code>— detallan los mensajes de error, códigos de salida y trazas exactas que explican el fallo del demonio.
  </div>
</details>

<details class="quiz-option incorrect">
  <summary>C) El fondo de pantalla del usuario.</summary>
  <div class="feedback">
    <div class="feedback-title">✗ Incorrecto</div>
    Es un ajuste puramente estético del entorno de escritorio sin relación con los procesos en segundo plano del sistema.
  </div>
</details>

<details class="quiz-option incorrect">
  <summary>D) El nombre de la carpeta Descargas.</summary>
  <div class="feedback">
    <div class="feedback-title">✗ Incorrecto</div>
    Los directorios personales del usuario no contienen información de diagnóstico ni auditoría de servicios del sistema.
  </div>
</details>

---

### Pregunta 8
¿Qué información contiene el archivo /etc/hostname?

<details class="quiz-option incorrect">
  <summary>A) La contraseña del usuario administrador.</summary>
  <div class="feedback">
    <div class="feedback-title">✗ Incorrecto</div>
    Los hashes cifrados de las contraseñas de usuario se almacenan de forma restringida en <code>/etc/shadow</code>.
  </div>
</details>

<details class="quiz-option correct">
  <summary>B) El nombre asignado al equipo.</summary>
  <div class="feedback">
    <div class="feedback-title">✓ ¡Exacto!</div>
    El fichero <code>/etc/hostname</code> almacena en texto plano el <strong>nombre de host (<em>hostname</em>)</strong> que identifica de manera única a la máquina dentro del sistema y en la red local (también gestionable mediante <code>hostnamectl</code>).
  </div>
</details>

<details class="quiz-option incorrect">
  <summary>C) El nombre del usuario activo</summary>
  <div class="feedback">
    <div class="feedback-title">✗ Incorrecto</div>
    El usuario actual de la sesión se consulta con comandos como <code>whoami</code> o la variable de entorno <code>$USER</code>.
  </div>
</details>

<details class="quiz-option incorrect">
  <summary>D) El estado de todos los servicios</summary>
  <div class="feedback">
    <div class="feedback-title">✗ Incorrecto</div>
    El estado dinámico de los servicios se consulta en tiempo real a través de <code>systemctl list-units --type=service</code>, no en <code>/etc/hostname</code>.
  </div>
</details>

---

### Pregunta 9
¿Para qué sirve el archivo /etc/hosts?

<details class="quiz-option incorrect">
  <summary>A) Para registrar exclusivamente trabajos de impresión.</summary>
  <div class="feedback">
    <div class="feedback-title">✗ Incorrecto</div>
    Las colas y trabajos de impresión se gestionan bajo <code>/var/spool/cups</code>, no en <code>/etc/hosts</code>.
  </div>
</details>

<details class="quiz-option incorrect">
  <summary>B) Para guardar las preferencias visuales del escritorio.</summary>
  <div class="feedback">
    <div class="feedback-title">✗ Incorrecto</div>
    La configuración del entorno gráfico se almacena en el directorio personal del usuario (por ejemplo, en <code>~/.config</code> o mediante <code>dconf</code>).
  </div>
</details>

<details class="quiz-option correct">
  <summary>C) Para establecer asociaciones locales entre nombres de equipos y direcciones IP.</summary>
  <div class="feedback">
    <div class="feedback-title">✓ ¡Exacto!</div>
    El archivo <code>/etc/hosts</code> actúa como una tabla estática de <strong>resolución local de nombres</strong> que mapea direcciones IP (como <code>127.0.0.1</code>) con nombres de dominio o <em>hostnames</em> antes de realizar consultas a servidores DNS externos.
  </div>
</details>

<details class="quiz-option incorrect">
  <summary>D) Para almacenar todas las contraseñas del sistema.</summary>
  <div class="feedback">
    <div class="feedback-title">✗ Incorrecto</div>
    Las cuentas y credenciales se gestionan mediante <code>/etc/passwd</code> y <code>/etc/shadow</code>.
  </div>
</details>

---

### Pregunta 10
¿Qué herramienta se utiliza para administrar servicios en Ubuntu?

<details class="quiz-option incorrect">
  <summary>A) regedit</summary>
  <div class="feedback">
    <div class="feedback-title">✗ Incorrecto</div>
    <code>regedit</code> es el Editor del Registro nativo de Microsoft Windows.
  </div>
</details>

<details class="quiz-option correct">
  <summary>B) systemctl</summary>
  <div class="feedback">
    <div class="feedback-title">✓ ¡Exacto!</div>
    <code>systemctl</code> es la herramienta principal de línea de comandos para controlar el gestor de arranque y servicios <strong>systemd</strong> en Ubuntu, permitiendo iniciar, detener, reiniciar, habilitar, deshabilitar y auditar el estado de cualquier demonio.
  </div>
</details>

<details class="quiz-option incorrect">
  <summary>C) Get-Service</summary>
  <div class="feedback">
    <div class="feedback-title">✗ Incorrecto</div>
    <code>Get-Service</code> es un <em>cmdlet</em> de PowerShell propio de entornos Windows para listar servicios.
  </div>
</details>

<details class="quiz-option incorrect">
  <summary>D) services.msc</summary>
  <div class="feedback">
    <div class="feedback-title">✗ Incorrecto</div>
    <code>services.msc</code> es la consola gráfica de administración de servicios (MMC) de Windows.
  </div>
</details>
