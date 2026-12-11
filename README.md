# Boost Reloading — Fabric 1.21.1

Mod cliente para Minecraft Java 1.21.1 con Fabric.

## Funcionamiento

- Revisa las 9 ranuras de la hotbar.
- Cuando una pila de cohetes llegue a 5 o menos, intenta completarla.
- La fuente de cohetes son exclusivamente las ranuras 9–35 del inventario principal.
- Nunca toma cohetes de las otras ranuras de la hotbar.
- Solo combina cohetes con los mismos componentes/datos para evitar mezclar variantes.
- Usa clics normales de inventario sincronizados con el servidor; no crea ni duplica objetos.
- No realiza acciones mientras una pantalla de inventario/cofre está abierta.

El mod rellena una pila de cohetes que ya exista en la hotbar; no crea una pila nueva en una ranura vacía.

## Requisitos para compilar

- Java 21
- Gradle 8.10.2
- Conexión a Internet para descargar Minecraft, Fabric Loom y Fabric API

Desde la carpeta del proyecto:

```bash
gradle build
```

El JAR se generará en `build/libs/`.

## Compilar con GitHub Actions

El repositorio incluye `.github/workflows/build.yml`. Sube el contenido de esta carpeta a la raíz de un repositorio GitHub y espera a que termine la acción **Build Boost Reloading**. En la ejecución, abre **Artifacts** y descarga `BoostReloading-Fabric-1.21.1`. El archivo instalable estará dentro del artefacto.

## Instalar en PojavLauncher

Copia el JAR compilado a la carpeta `mods` de la instancia de Minecraft 1.21.1 que use Fabric. Asegúrate de tener Fabric API instalado para 1.21.1.

## Estado

Este paquete contiene el código fuente y el flujo de compilación. No contiene un JAR compilado ni probado. La compilación requiere descargar dependencias externas; no se pudo ejecutar en el entorno de preparación sin acceso a Internet.
