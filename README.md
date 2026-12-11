# ccna-switch-initial-config-lab

# Cisco IOS Switch: Initial Hardening & SVI Management

![Platform](https://img.shields.io/badge/Platform-Cisco%20IOS%2015.0-1BA0D7?style=flat-square&logo=cisco)
![Focus](https://img.shields.io/badge/Focus-CCNA%20%7C%20NOC%20Operations-2EA44F?style=flat-square)
![Simulator](https://img.shields.io/badge/Lab-Cisco%20Packet%20Tracer-00BCEB?style=flat-square)

Laboratorio de aprovisionamiento inicial y aseguramiento básico (**baseline security**) para switches de capa 2 Cisco IOS. El proyecto cubre el control de acceso local, cifrado de credenciales en memoria, avisos legales de acceso, habilitación de interfaces virtuales de administración (**SVI**) y persistencia en memoria no volátil (**NVRAM**).

---

## Tabla de Direccionamiento y Dispositivos

| Dispositivo | Modelo / IOS | Interfaz | Dirección IP | Máscara de Subred | Función Principal |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **S1** | Cisco 2960 (IOS 15.0) | `VLAN 1` | Preasignada | `255.255.255.0` | Hardening completo y activación de SVI |
| **S2** | Cisco 2960 (IOS 15.0) | `VLAN 1` | `192.168.1.3` | `255.255.255.0` | Asignación de IP administrativa y activación |

---

## Arquitectura de Seguridad Implementada

1. **Control de Acceso Físico (`line console 0`):** Bloqueo de la interfaz CLI directa mediante autenticación por contraseña antes de otorgar acceso al modo EXEC usuario (`>`).
2. **Separación de Privilegios (`enable secret`):** Protección del modo EXEC privilegiado (`#`) mediante hash MD5 (**Type 5**), anulando el uso de claves en texto plano (`enable password`).
3. **Cifrado de Archivo de Configuración (`service password-encryption`):** Ofuscación automática (**Type 7**) de todas las credenciales restantes dentro de `running-config` para evitar exposición visual.
4. **Banner Legal (`banner motd`):** Notificación explícita previa al inicio de sesión advirtiendo restricción de acceso únicamente a personal autorizado.
5. **Gestión Remota (`interface vlan 1`):** Habilitación administrativa (`no shutdown`) y direccionamiento IPv4 sobre la interfaz virtual del switch.

---

## Guía de Implementación Paso a Paso

### 1. Acceso al Modo Privilegiado y Auditoría Inicial
Ingresar al modo EXEC privilegiado y verificar el estado base del dispositivo antes de aplicar cambios:
```ios
Switch> enable
Switch# show running-config
```

### 2. Identificación del Dispositivo (`hostname`)
Asignar un nombre único para identificar el equipo en la red y evitar confusiones operativas:
```ios
Switch# configure terminal
Switch(config)# hostname S1
S1(config)#
```

### 3. Aseguramiento de Línea de Consola (`line console 0`)
Configurar la contraseña de acceso físico al equipo y habilitar la verificación de login:
```ios
S1(config)# line console 0
S1(config-line)# password letmein
S1(config-line)# login
S1(config-line)# exit
```
> **Nota de laboratorio:** Las credenciales utilizadas (`letmein`, `c1$c0`, `itsasecret`) son estrictamente demostrativas para entornos de simulación.

### 4. Protección del Modo EXEC Privilegiado y Cifrado
Configurar primero la clave tradicional, luego reemplazarla funcionalmente por un secreto encriptado (MD5 Type 5) y finalmente activar el cifrado global para las contraseñas en texto plano:
```ios
S1(config)# enable password c1$c0
S1(config)# enable secret itsasecret
S1(config)# service password-encryption
```
* **Comportamiento técnico en Cisco IOS:** Cuando coexisten `enable password` y `enable secret`, IOS ignora la primera y exige únicamente `enable secret`. El comando `service password-encryption` cifra la clave de consola y la antigua `enable password` con algoritmo Type 7 en la configuración activa.

### 5. Configuración del Mensaje del Día (`banner motd`)
Definir un delimitador (por ejemplo `#`) que no aparezca dentro del texto del mensaje:
```ios
S1(config)# banner motd #This is a secure system. Authorized Access Only!#
```

### 6. Activación y Direccionamiento de SVI (`VLAN 1`)

* **En S1 (interfaz con IP previa en estado `administratively down`):**
```ios
S1(config)# interface vlan 1
S1(config-if)# no shutdown
S1(config-if)# end
```

* **En S2 (asignación de dirección IPv4 y activación de interfaz):**
```ios
S2# configure terminal
S2(config)# interface vlan 1
S2(config-if)# ip address 192.168.1.3 255.255.255.0
S2(config-if)# no shutdown
S2(config-if)# end
```
> **Nota de buenas prácticas:** En entornos de producción reales, la SVI de administración debe migrarse fuera de la `VLAN 1` nativa hacia una VLAN dedicada de gestión.

### 7. Persistencia en NVRAM
Copiar la configuración activa (`running-config`) hacia la memoria de arranque (`startup-config`) para evitar pérdida de datos tras un reinicio:
```ios
S1# copy running-config startup-config
Destination filename [startup-config]? [Enter]
Building configuration...
[OK]
```

---

## Comandos de Verificación y Troubleshooting

| Comando | Propósito de Diagnóstico | Resultado Esperado |
| :--- | :--- | :--- |
| `show running-config` | Auditar contraseñas cifradas y banner | `enable secret 5 $1$...` y `password 7 ...` visibles |
| `show ip interface brief` | Verificar estado de Capa 1/2 y IP de SVI | `Vlan1` con IP asignada y estado `up / up` |
| `show startup-config` | Confirmar guardado correcto en NVRAM | Configuración idéntica a `running-config` |

---

## Archivos del Repositorio
* [`configs/S1-initial-hardening.cfg`](configs/S1-initial-hardening.cfg): Bloque limpio listo para importar en CLI de Switch 1.
* [`configs/S2-svi-management.cfg`](configs/S2-svi-management.cfg): Bloque limpio de direccionamiento SVI para Switch 2.

Guía técnica y scripts de configuración para el aprovisionamiento inicial, endurecimiento de seguridad (hardening) y gestión administrativa mediante SVI (VLAN 1) en switches Cisco IOS.

Topics (etiquetas para visibilidad):cisco cisco-ios ccna packet-tracer networking network-security vlan switch-configuration noc infrastructure
