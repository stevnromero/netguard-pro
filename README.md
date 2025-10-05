# netguard-pro



\# NetGuard Pro



\## ✨ Descripción / Description



\*\*ESPAÑOL:\*\*

NetGuard Pro te da el control total sobre qué aplicaciones pueden conectarse a Internet en tu teléfono Android, sin necesidad de permisos root. Desde la propia app puedes decidir si una aplicación usa Wi-Fi, datos móviles o ninguna conexión. Además, te muestra cuánta información consume cada una, para que puedas detectar fácilmente qué apps trabajan en segundo plano o gastan más de lo necesario.



\*\*ENGLISH:\*\*

NetGuard Pro gives you full control over which apps can connect to the Internet on your Android phone, with no root permissions required. You can decide whether an app uses Wi-Fi, mobile data, or no connection at all. It also shows how much data each app consumes, so you can easily detect background activity or excessive usage.



---



\## 👤 Para quién está pensada / Target Audience



\*\*ESPAÑOL:\*\*

NetGuard Pro está dirigida a quienes quieren cuidar su privacidad y tener un teléfono más eficiente. Es ideal si buscas reducir el consumo de datos o batería, si te preocupa la cantidad de información que tus apps envían sin avisar o si simplemente quieres saber qué ocurre en tu dispositivo. También resulta práctica para padres que desean gestionar qué aplicaciones pueden conectarse en los móviles de sus hijos.



\*\*ENGLISH:\*\*

NetGuard Pro is designed for users who want to protect their privacy and make their phones more efficient. It is ideal for reducing data or battery consumption, preventing apps from sending data silently, or simply monitoring device activity. It is also useful for parents managing app connectivity on their children’s devices.



---



\## 🔎 Propósito principal / Main Purpose



\*\*ESPAÑOL:\*\*

El objetivo de NetGuard Pro es darte la tranquilidad de saber que solo las aplicaciones que tú elijas pueden acceder a Internet. Así se evitan fugas de datos, se ahorra energía y se limita la actividad en segundo plano.



\*\*ENGLISH:\*\*

The main goal of NetGuard Pro is to give you peace of mind by ensuring that only the apps you choose can access the Internet. This prevents data leaks, saves energy, and reduces background activity.



---



\## ⚙️ Características / Features



\*\*ESPAÑOL:\*\*



\* Control individual de acceso a Internet (Wi-Fi / datos móviles)

\* Bloqueo de actividad en segundo plano

\* Estadísticas de consumo por aplicación

\* Compatibilidad con Android 10+

\* Sin permisos root



\*\*ENGLISH:\*\*



\* Individual Internet access control (Wi-Fi / mobile data)

\* Background activity blocking

\* Per-app data usage statistics

\* Android 10+ compatibility

\* No root required



---



\## 🔧 Instalación / Installation



\*\*ESPAÑOL:\*\*



1\. Instalar Git desde \[https://git-scm.com](https://git-scm.com).

2\. Crear un repositorio local:



&nbsp;  ```bash

&nbsp;  mkdir NetGuard-Pro

&nbsp;  cd NetGuard-Pro

&nbsp;  git init

&nbsp;  ```

3\. Crear el repositorio remoto en GitHub y conectar:



&nbsp;  ```bash

&nbsp;  git remote add origin https://github.com/usuario/NetGuard-Pro.git

&nbsp;  git branch -M main

&nbsp;  git push -u origin main

&nbsp;  ```

4\. Subir archivos y mantener actualizaciones con `git add`, `git commit` y `git push`.



\*\*ENGLISH:\*\*



1\. Install Git from \[https://git-scm.com](https://git-scm.com).

2\. Create a local repository:



&nbsp;  ```bash

&nbsp;  mkdir NetGuard-Pro

&nbsp;  cd NetGuard-Pro

&nbsp;  git init

&nbsp;  ```

3\. Create a remote GitHub repository and connect:



&nbsp;  ```bash

&nbsp;  git remote add origin https://github.com/user/NetGuard-Pro.git

&nbsp;  git branch -M main

&nbsp;  git push -u origin main

&nbsp;  ```

4\. Use `git add`, `git commit`, and `git push` to manage updates.



---



\## 🧠 Uso / Usage



\*\*ESPAÑOL:\*\*



1\. Abre la app y activa el servicio principal.

2\. Acepta el permiso de VPN local.

3\. Configura reglas por aplicación (Wi-Fi, datos móviles, o ambos bloqueados).

4\. Define filtros personalizados (por IP, dominio, etc.).

5\. Verifica las conexiones bloqueadas mediante las estadísticas.



\*\*ENGLISH:\*\*



1\. Open the app and start the main service.

2\. Grant the required local VPN permission.

3\. Configure per-app rules (Wi-Fi, mobile data, or both blocked).

4\. Define custom filters (by IP, domain, etc.).

5\. Check blocked connections via real-time statistics.



---



\## 🖊️ Configuración / Configuration



| Variable           | Tipo / Type  | Descripción / Description                                              |

| ------------------ | ------------ | ---------------------------------------------------------------------- |

| VPN\_INTERFACE\_NAME | String       | Nombre de la interfaz virtual (default: tun0) / Virtual interface name |

| NOTIFICATION\_ID    | Int          | Identificador del servicio en primer plano / Foreground service ID     |

| VPN\_MTU            | Int          | Unidad máxima de transmisión / Max transmission unit                   |

| ALLOWED\_APPS       | List<String> | Lista de apps con conexión permitida / Allowed apps list               |

| BLOCKED\_APPS       | List<String> | Lista de apps bloqueadas / Blocked apps list                           |

| STATS\_INTERVAL     | Long         | Intervalo de actualización / Update interval (ms)                      |



---



\## 🖥️ Tecnologías utilizadas / Technologies Used



\* Lenguajes / Languages: Java, Kotlin

\* Framework: Android SDK

\* Librerías / Libraries: AndroidX

\* Sistema de compilación / Build system: Gradle



---



\## 📚 Contribuir / Contribute



\*\*ESPAÑOL:\*\*



1\. Realiza un \*fork\* del repositorio.

2\. Clona tu copia: `git clone https://github.com/tu-usuario/NetGuard-Pro.git`.

3\. Crea una rama: `git checkout -b feature/nueva-funcionalidad`.

4\. Realiza los cambios y pruebas.

5\. Crea un Pull Request.



\*\*ENGLISH:\*\*



1\. Fork the repository.

2\. Clone your copy: `git clone https://github.com/your-user/NetGuard-Pro.git`.

3\. Create a branch: `git checkout -b feature/new-feature`.

4\. Make and test your changes.

5\. Open a Pull Request.



---



\## 🔖 Licencia / License



Este proyecto puede distribuirse bajo las licencias \*\*MIT\*\* o \*\*Apache 2.0\*\*.

This project may be distributed under the \*\*MIT\*\* or \*\*Apache 2.0\*\* license.



---



\## 📧 Contacto / Contact



\*\*Empresa / Company:\*\* NetGuard Pro

\*\*Email:\*\* \[soporte@netguardpro.com](mailto:soporte@netguardpro.com)

\*\*Website:\*\* \[https://www.netguardpro.com](https://www.netguardpro.com)

\*\*GitHub:\*\* \[https://github.com/netguardpro](https://github.com/netguardpro)

\*\*LinkedIn:\*\* \[https://www.linkedin.com/company/netguard-pro](https://www.linkedin.com/company/netguard-pro)

\*\*Twitter:\*\* \[https://twitter.com/netguardpro](https://twitter.com/netguardpro)



---



\## 👨‍💻 El Rol del Especialista en Soporte TI / The Role of the IT Support Specialist



\*\*ESPAÑOL:\*\*

En tecnología, la seguridad ya no es solo una opción; es algo que debemos tener presente en cada paso. Desde mi experiencia como Especialista en Soporte TI, he aprendido que cuidar nuestros sistemas es cuidar también la confianza de quienes usan nuestros productos.



Herramientas como NetGuard Pro nos ayudan a monitorear accesos, detectar comportamientos extraños y gestionar riesgos antes de que se conviertan en problemas graves. Si trabajamos con la nube o contenedores, la seguridad debe estar presente desde el inicio. Implementar cifrado, segmentación tipo Zero Trust o planificar todo como código es esencial para la resiliencia.



\*\*ENGLISH:\*\*

In technology, security is no longer optional; it must be considered at every step. From my experience as an IT Support Specialist, I’ve learned that protecting systems means protecting user trust.



Tools like NetGuard Pro help monitor access, detect unusual behavior, and manage risks before they become serious problems. When working with cloud or containerized systems, security must be built in from the start. Implementing encryption, Zero Trust segmentation, and infrastructure-as-code practices is essential for reliability and resilience.



---



\## 🔗 Referencias / References



\*\*APA:\*\*

RetGuard Dev Team. (2025). \*README - NETGUARD PRO\* (Versión 1.0). Recuperado de \[https://github.com/netguardpro](https://github.com/netguardpro)



\*\*Chicago:\*\*

RetGuard Dev Team. \*README - NETGUARD PRO.\* Versión 1.0. Documentación de software. NetGuard Pro, 2025.



\*\*ISO 690:\*\*

NETGUARD PRO. RetGuard Dev Team, autor. \*README - NETGUARD PRO.\* Versión 1.0. \[Software y Documentación]. Disponible en: \[https://github.com/netguardpro](https://github.com/netguardpro)



