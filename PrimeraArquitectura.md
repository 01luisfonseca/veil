


Aquí tienes el **Documento de Arquitectura (Blueprint Técnico)**. Está redactado directamente al grano, aplicando la regla del 80/20. Este es nuestro contrato de diseño; si algo no está aquí, no se programa.

---

# DOCUMENTO DE ARQUITECTURA: Red Mesh de Mensajería E2EE

## 1. Visión Global
Sistema de mensajería descentralizado, cifrado de extremo a extremo (E2EE), sin servidores centrales de almacenamiento. Utiliza una arquitectura en dos capas: una red Mesh de nodos de enrutamiento sin estado (Stateless) y clientes móviles "tontos" pero seguros que manejan la criptografía y el almacenamiento.

## 2. Topología de la Red y Componentes

### A. Cliente Móvil (React Native)
*El único lugar donde los mensajes existen en texto plano.*
*   **Rol:** Interfaz de usuario, bóveda criptográfica y almacenamiento persistente. NO enruta tráfico de terceros.
*   **Comunicación:** Conexión vía **WebSocket** hacia un Nodo Local.
*   **Almacenamiento:** Base de datos nativa local (`react-native-quick-sqlite` o `WatermelonDB`). Cero uso de `AsyncStorage`.
*   **Criptografía:** 
    *   Intercambio de llaves público: **Out-of-band** (QR, texto, Signal).
    *   Derivación de llaves: **ECDH** (Elliptic Curve Diffie-Hellman).
    *   Cifrado de payload: **AES-GCM**.
*   **Resiliencia:** Manejo de idempotencia. Ignora silenciosamente paquetes con UUIDs (v4) ya existentes en la base de datos local.

### B. Nodo Local (Go)
*El caballo de batalla. Diseñado para ser rápido, concurrente y desechable.*
*   **Rol:** Adaptador entre el cliente móvil (WebSocket) y la red Mesh (libp2p).
*   **Estado:** **Stateless** (Sin base de datos). Solo mantiene un mapa en memoria de conexiones activas (`map[string]*websocket.Conn`) y el caché efímero nativo de red.
*   **Tecnología Mesh:** Integración estricta de **`go-libp2p`**.
    *   *Enrutamiento y Descubrimiento:* **Kademlia DHT** (para encontrar qué nodo tiene a qué cliente conectado).
    *   *Transmisión:* **Gossipsub** (para el enrutamiento de paquetes y mitigación de tormentas de broadcast usando su `mcache` interno).
*   **Despliegue:** Binario compilado que se ejecuta en una PC, Raspberry Pi o servidor doméstico del usuario.

### C. Nodo Fundador (VPC / Cloud)
*El ancla de la red.*
*   **Rol:** Nodo *Bootstrap* de libp2p. Su única función es tener una IP pública estática para que los Nodos Locales aislados detrás de un NAT tengan un punto de entrada garantizado para unirse al enjambre (*swarm*).
*   **Comportamiento:** No almacena mensajes, no lee payloads (están cifrados) y puede reiniciarse sin afectar la integridad de los datos.

---

## 3. Flujo de Vida del Mensaje (Ejecución Atómica)

Este es el único flujo válido para transmitir un mensaje. Garantiza resiliencia y cero bucles lógicos:

1.  **Emisión:** App A cifra el texto, genera un `UUID` y un payload. Lo envía por WebSocket al Nodo A.
2.  **Propagación:** Nodo A inyecta el payload en la red Mesh usando `go-libp2p`.
3.  **Prevención de Bucles (Capa Red):** Los nodos intermedios usan `Gossipsub mcache`. Si ven el mismo paquete de red dos veces, lo descartan.
4.  **Recepción:** Nodo B recibe el paquete y lo empuja por WebSocket a la App B.
5.  **Deduplicación (Capa App):** App B verifica el `UUID`. Si ya lo tiene, hace `return` silencioso. Si es nuevo, lo descifra, lo guarda en SQLite y notifica al usuario.
6.  **Confirmación (ACK):** App B genera un mensaje automático del sistema `{ ackFor: "UUID" }` y repite el proceso inverso. App A recibe el ACK y actualiza la UI (✓✓).

---

## 4. Decisiones Técnicas (Build vs. Buy & Restricciones)

*   **Identidad y Autenticación:** *Buy (Delegado al usuario).* No hay registro ni contraseñas. La identidad se basa puramente en pares de llaves criptográficas intercambiadas fuera del sistema. **Ahorro masivo en alcance y complejidad de seguridad.**
*   **Enrutamiento P2P:** *Buy (go-libp2p).* Evita +6 meses de desarrollo de algoritmos de ruteo matemático, solucionando NAT Traversal y prevención de bucles por defecto.
*   **Garantía de Entrega:** *Build (Idempotencia + ACKs lógicos).* Renunciamos a la garantía "exactamente una vez" de la red. Abrazamos "al menos una vez" y lo controlamos a nivel base de datos en el cliente.

---

## 5. Próximo Paso de Ejecución (Checkpoint)

Siguiendo la regla de *Linus Torvalds*: "Hazlo simple o no lo hagas", y para aislar la complejidad, el primer hito técnico será **exclusivamente la capa de red Go**.

**Objetivo del Commit #1:**
Crear un archivo `main.go` que levante un nodo libp2p, se conecte a otro nodo en la misma máquina local (usando mDNS para auto-descubrimiento, sin VPC aún) y envíe un string en texto plano ("Ping") que el otro nodo reciba ("Pong"). Nada de WebSockets ni React Native todavía.

---

**Arquitectura congelada.** Léelo, confírmame si el mapa mental es exactamente el que visualizabas. Si estás de acuerdo, dame la señal y empezamos a tirar el código del Commit #1. ¿Qué dices?