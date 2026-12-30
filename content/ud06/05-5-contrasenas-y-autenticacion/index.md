+++
title = "5. Contraseñas y autenticación"
weight = 5
+++

## 5.1. La importancia de las contraseñas

```mermaid
graph TD
  Len[Longitud] --> Ent[Entropía]
  Comp[Complejidad] --> Ent
  Uniq[Unicidad] --> Riesgo[Menor impacto en brechas]
  Gest[Gestor de contraseñas] --> Uniq
```

_Factores que aumentan la entropía y reducen el riesgo._

- Una **contraseña** robusta debe combinar **longitud** (preferiblemente ≥ **14** caracteres) y **complejidad** (mezcla de letras, números y símbolos) o, mejor aún, una **passphrase** formada por varias palabras aleatorias.
- La **entropía** efectiva aumenta más por la longitud que por símbolos exóticos; prioriza frases largas y únicas frente a patrones predecibles.
- Evita la **reutilización**: una filtración en un servicio expone cuentas en otros; usa un **gestor de contraseñas** para generar y almacenar claves únicas.
- Distingue entre ataques **en línea** (limitados por intentos) y **fuera de línea** (cracking de hashes); para estos últimos, la longitud es decisiva.
- Activa alertas de **credenciales expuestas** y cambia inmediatamente las afectadas; verifica si tus correos aparecen en bases públicas.

Conceptos clave: **longitud**, **complejidad**, **no reutilización**, **gestores de contraseñas**.

Caso real: una brecha expuso contraseñas reutilizadas; usuarios que repetían la misma clave en varios servicios vieron comprometidas sus cuentas en cadena.

## 5.2. Buenas prácticas en la gestión de contraseñas

```mermaid
graph LR
  MFA --> Reduccion[Reducción de accesos indebidos]
  Auditoria[Auditoría de bóveda] --> Higiene
  Listas[Bloqueo de contraseñas comunes] --> Higiene
  Higiene --> Reduccion
```

_Buenas prácticas que elevan la higiene de credenciales y reducen ataques._

- Habilita **MFA** siempre que sea posible; prioriza métodos **resistentes al {{< g "phishing" "phishing" >}}** (por ejemplo, **FIDO2/WebAuthn** con llaves de seguridad).
- Usa un **gestor de contraseñas** con sincronización segura, **{{< g "cifrado" "cifrado" >}}** de bóveda y opción de **auditoría** (detección de contraseñas débiles/repetidas).
- Define políticas basadas en **riesgo**: no fuerces cambios periódicos innecesarios; sí exige cambio tras **sospecha de compromiso**.
- Bloquea **contraseñas comunes** y filtradas (listas de denegación); impón **mínimos de longitud** y evita requisitos que induzcan patrones predecibles.
- Implementa **protecciones anti-fuerza bruta**: límites de intento, **CAPTCHA** adaptativo y **listas de bloqueo** por IP anómala.
- Establece **procedimientos de recuperación** seguros: verificación de identidad, **códigos de respaldo** y revocación de factores perdidos.

Conceptos clave: **MFA**, **rotación basada en riesgo**, **phishing-resistant MFA**, **contraseñas únicas**.

Caso real: tras implementar MFA y un gestor corporativo, una empresa redujo en 90% los accesos no autorizados por credenciales filtradas.

## 5.3. Autenticación multifactor (MFA)

{{< ilustra id="factores" alt="Tres factores de autenticación: algo que sabes, una contraseña; algo que tienes, el móvil; algo que eres, la huella. La doble verificación usa dos de grupos distintos; dos contraseñas siguen siendo un solo factor." pie="Doble factor es usar dos columnas distintas, no dos cosas de la misma." >}}

### Factores de autenticación

```mermaid
graph TD
  Sabes[Algo que sabes] --> Riesgos1[Phishing · fuerza bruta]
  Tienes[Algo que tienes] --> Riesgos2[Pérdida · SIM swapping]
  Eres[Algo que eres] --> Riesgos3[Privacidad · revocación]
  FIDO2[Factor FIDO2/WebAuthn] --> Alta[Alta resistencia al phishing]
```

_Comparativa de factores y fortaleza frente a phishing._

- **Algo que sabes**: contraseña o **PIN**; vulnerable a **phishing** y **shoulder surfing**.
- **Algo que tienes**: **token hardware** (FIDO2), app **TOTP** o **push**; los SMS son más débiles por **SIM swapping**.
- **Algo que eres**: **biometría** (huella, rostro); cómodo pero con retos de **privacidad** y **revocación**.
- Recomendado: factores **resistentes al phishing** (FIDO2/WebAuthn), con **enrolamiento** controlado, **códigos de recuperación** y políticas de **revocación**.

Conceptos clave: **algo que sabes**, **algo que tienes**, **algo que eres**, **tokens FIDO2**.

Caso real: un ataque de phishing obtuvo la contraseña de un directivo, pero el uso de llave física FIDO2 bloqueó el acceso.

### Tabla comparativa — Sección 5

| Factor | Ejemplos | Fortalezas | Debilidades |
|---|---|---|---|
| Algo que sabes | Contraseña, PIN, passphrase | Fácil de desplegar | Phishing, reutilización, fuerza bruta |
| Algo que tienes | Token FIDO2, app OTP, SMS | Resistencia a phishing (FIDO2) | Pérdida/robo del dispositivo |
| Algo que eres | Huella, rostro, voz | No se puede “olvidar” | Privacidad, spoofing, revocación |

### Ejemplos reales — Sección 5

- Campañas de password spraying tuvieron éxito en cuentas sin MFA; se mitigó con FIDO2.
- Robo de móvil con app OTP comprometió accesos; política de revocación inmediata evitó abuso.
- Gestores de contraseñas permitieron contraseñas únicas largas sin fricción para usuarios.

### Resumen de la sección 5

- Las contraseñas por sí solas son insuficientes; combinar con MFA es esencial.
- Factores resistentes al phishing (FIDO2) ofrecen la mayor protección práctica.
- La higiene de contraseñas (no reutilizar, longitud) y gestores reducen riesgos dramáticamente.
- Las políticas de revocación y recuperación deben estar definidas y probadas.

---

{{< animacion titulo="Por qué la autenticación multifactor protege aunque roben la contraseña" alto="240" >}}
nodos:
  - {id: atk, x: 70, y: 70, t: "Atacante", sub: "tiene tu contraseña", forma: pc, w: 120, h: 64, c: 6}
  - {id: web, x: 320, y: 100, t: "Tu correo", sub: "inicio de sesión", w: 150, h: 64, c: 5}
  - {id: tu, x: 570, y: 50, t: "Tú", sub: "con tu móvil", forma: pc, w: 100, h: 62, c: 1}
  - {id: mov, x: 570, y: 170, t: "Código del móvil", sub: "cambia cada 30 s", w: 140, h: 48, c: 3}
  - {id: res, x: 320, y: 195, t: "", forma: etiqueta, w: 250, h: 28, c: 2}
pasos:
  - texto: "Con **solo contraseña**, quien la consiga (por un phishing, una filtración…) entra desde cualquier parte del mundo."
    mostrar: [atk, web, res]
    cambiar: {res: "1 factor: la contraseña"}
    viaje: [{de: atk, a: web, t: "contraseña", c: 6}]
  - texto: "Con **MFA**, la contraseña es solo el primer factor. El sistema pide un segundo, de otro tipo: algo que **tienes** (el móvil)."
    mostrar: [tu, mov]
    cambiar: {res: "2 factores: contraseña + móvil"}
    resaltar: [mov]
  - texto: "El atacante conoce la contraseña, pero el código llega **a tu móvil**, no al suyo."
    resaltar: [atk, web]
    viaje: [{de: atk, a: web, t: "contraseña", c: 6, dur: 800}, {de: web, a: tu, t: "pide código", c: 5, tras: 850, dur: 900}]
  - texto: "Sin el segundo factor, el acceso se **deniega**. Y tú, que sí tienes el móvil, entras sin problema."
    cambiar: {res: "Acceso denegado al atacante"}
    resaltar: [res]
    viaje: [{de: tu, a: web, t: "código 482 913", c: 2}]
  - texto: "Los tres tipos de factor: algo que **sabes** (contraseña, PIN), algo que **tienes** (móvil, llave física) y algo que **eres** (huella, cara). Mejor combinar tipos distintos."
    resaltar: [mov]
{{< /animacion >}}
