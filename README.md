# AIÓN - Núcleo

Sistema de gobernanza y gestión de recursos basado en coherencia y transparencia.

## 🛡️ Política de Reconstrucción de Inputs (Invertibilidad Controlada)

En respuesta a la demostración de inyectividad en LLMs (Paper Oct 2025), AIÓN adopta una postura de **privacidad por diseño**. Reconocemos que la memoria es perfecta, por lo que el acceso a ella debe ser restringido.

### 1. Principio de No-Retención Centralizada
- AIÓN opera bajo una arquitectura **Local-First**. Los cómputos sensibles (`m`, `c`, `I`) ocurren en el entorno del usuario (Observer/Metric Engine).
- Los nodos de la red solo reciben y validan el `inputsHash` (SHA-256) y la raíz de Merkle. **No almacenamos estados mentales crudos en servidores públicos.**

### 2. Protocolo de Acceso a Inversión
La reconstrucción de los datos originales a partir de un hash o estado latente está estrictamente gobernada:
- **Soberanía:** Solo el usuario propietario de los datos (`User Address`) tiene derecho a solicitar la reconstrucción de sus propios inputs.
- **Gobernanza Multi-Firma:** Ningún rol individual del sistema (`Treasurer`, `Publisher`, `Pauser`) posee los permisos técnicos ni las llaves criptográficas para invertir los datos de un usuario unilateralmente.
- **Mecanismo de Emergencia:** En caso de auditoría crítica, se requiere un consenso de **2 de 3** guardianes del Consejo del Ojo + la firma del usuario afectado.

### 3. Garantía de Roles (Smart Contracts)
- El contrato `Distributor` y `Treasury` están limitados a verificar pruebas criptográficas (Merkle Proofs). No tienen funciones de lectura (`read`) sobre los payloads de datos históricos, asegurando que la "caja de cristal" tenga cortinas digitales inamovibles.
