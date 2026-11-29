<p align="center"><img src="assets/file_00000000dc1081fb9ec6770f6523c029.png" alt="BLACKARCH OPS | Tails Encrypted Persistence" width="100%"></p>

<h1 align="center">Tails Encrypted Persistence</h1>

<p align="center"><strong>BLACKARCH OPS | Research &amp; Investigation</strong></p>

**Guía paso a paso para instalar Tails Linux en USB y configurar almacenamiento persistente cifrado. Documentación de privacidad de BLACKARCH OPS.**

[English](README.md) | [Instalación oficial de Tails](https://tails.net/install/)

<p align="center">
<img alt="Tails" src="https://img.shields.io/badge/Tails-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=tails">
<img alt="Linux" src="https://img.shields.io/badge/Linux-101015?style=for-the-badge&amp;logo=linux&amp;logoColor=E82127">
<img alt="Tor" src="https://img.shields.io/badge/Tor-101015?style=for-the-badge&amp;logo=torproject&amp;logoColor=E82127">
<img alt="USB" src="https://img.shields.io/badge/USB-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cGF0aCBkPSJNMTIgMjFWM20tMyAzIDMtMyAzIDNNMTIgMTNsLTYtM1Y2bTYgMTEgNi0zdi00Ii8%2BPGNpcmNsZSBjeD0iNiIgY3k9IjQiIHI9IjIiLz48cmVjdCB4PSIxNiIgeT0iNiIgd2lkdGg9IjQiIGhlaWdodD0iNCIvPjwvc3ZnPg%3D%3D">
<img alt="LUKS" src="https://img.shields.io/badge/LUKS-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cmVjdCB4PSI1IiB5PSIxMCIgd2lkdGg9IjE0IiBoZWlnaHQ9IjExIiByeD0iMiIvPjxwYXRoIGQ9Ik04IDEwVjZhNCA0IDAgMCAxIDggMHY0TTEyIDE0djMiLz48L3N2Zz4%3D">
<img alt="Encryption" src="https://img.shields.io/badge/Encryption-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cmVjdCB4PSI1IiB5PSIxMCIgd2lkdGg9IjE0IiBoZWlnaHQ9IjExIiByeD0iMiIvPjxwYXRoIGQ9Ik04IDEwVjZhNCA0IDAgMCAxIDggMHY0TTEyIDE0djMiLz48L3N2Zz4%3D">
<img alt="Persistence" src="https://img.shields.io/badge/Persistence-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cmVjdCB4PSIzIiB5PSI1IiB3aWR0aD0iMTgiIGhlaWdodD0iMTQiIHJ4PSIzIi8%2BPHBhdGggZD0iTTMgMTNoMThtLTEzIDNoMW0zIDBoMSIvPjwvc3ZnPg%3D%3D">
<img alt="Privacy" src="https://img.shields.io/badge/Privacy-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cGF0aCBkPSJNMTIgMmw5IDR2NmMwIDUtNCA4LTkgMTAtNS0yLTktNS05LTEwVjZ6TTggMTJsMyAzIDUtNiIvPjwvc3ZnPg%3D%3D">
</p>

## Resumen del proyecto

| **BLACKARCH OPS / PERFIL DEL PROYECTO** | **DETALLES** |
|:---|:---|
| **Proyecto** | Tails Encrypted Persistence |
| **Categoría** | Guía de instalación USB y almacenamiento cifrado |
| **Plataforma** | Tails Linux / arranque USB |
| **Enfoque** | Privacidad, Tor y persistencia cifrada opcional |
| **Contenido** | Documentación de instalación en inglés y español |
| **Alcance** | Guía educativa independiente, no una distribución modificada de Tails |

## Ruta de instalación

| **FASE** | **OBJETIVO** | **SECCIÓN** |
|:---:|:---|:---|
| **01** | Descargar Tails del sitio oficial | [Descarga](#1-descargar-tails) |
| **02** | Instalar Tails en la memoria USB elegida | [Instalación USB](#2-instalar-tails-en-usb) |
| **03** | Iniciar Tails por primera vez | [Primer arranque](#3-iniciar-tails) |
| **04** | Crear opcionalmente almacenamiento persistente cifrado | [Persistencia](#4-activar-almacenamiento-persistente-cifrado-opcional) |
| **05** | Comprobar arranque y persistencia | [Verificación](#5-verificación-básica) |

> **SEGURIDAD DE DATOS / IMPORTANTE:** Instalar Tails borra la memoria USB seleccionada. Verifica el dispositivo de destino y respalda tus datos antes de continuar.

## Descripción

Tails es un sistema operativo centrado en la privacidad que arranca desde una memoria USB y dirige sus conexiones a Internet a través de Tor. El **almacenamiento persistente** opcional permite conservar determinados datos cifrados entre sesiones.

Este repositorio documenta una instalación sencilla y su configuración básica. **No** incluye una versión modificada de Tails, un instalador propio ni un sistema de cifrado desarrollado por nosotros.

## Requisitos

- Computadora compatible con la versión actual de Tails y capaz de arrancar desde USB.
- Memoria USB adecuada. **Instalar Tails borra la unidad USB seleccionada.** Consulta los requisitos actuales en el sitio oficial.
- Conexión a Internet para descargar Tails.
- Una contraseña robusta y única si activas el almacenamiento persistente.

## 1. Descargar Tails

1. Visita [tails.net/install](https://tails.net/install/).
2. Elige las instrucciones oficiales correspondientes al sistema operativo desde el que prepararás la memoria USB.
3. Descarga Tails y sigue las indicaciones oficiales de verificación.

## 2. Instalar Tails en USB

1. Respalda los archivos importantes de la memoria USB de destino.
2. Sigue las instrucciones oficiales para grabar Tails en esa memoria.
3. **Comprueba cuidadosamente la unidad seleccionada** antes de confirmar cualquier borrado o escritura.
4. Expulsa la memoria de forma segura al terminar.

Esta guía evita comandos de escritura de discos porque los nombres de dispositivos varían y seleccionar la unidad incorrecta puede destruir datos.

## 3. Iniciar Tails

1. Conecta la memoria USB de Tails.
2. Abre el menú de arranque de tu computadora y selecciona el dispositivo USB.
3. Sigue las indicaciones de la pantalla de bienvenida de Tails.
4. Comprueba que el escritorio se inicia normalmente.

Para problemas de arranque, consulta la [guía oficial de instalación](https://tails.net/install/).

## 4. Activar almacenamiento persistente cifrado (opcional)

1. En Tails, abre **Persistent Storage** mediante la interfaz actual.
2. Crea el almacenamiento persistente y establece una contraseña robusta y única.
3. Habilita solamente las funciones de persistencia que necesites.
4. Reinicia Tails, desbloquea el almacenamiento y comprueba que los datos seleccionados sigan disponibles.

El almacenamiento persistente **no** sustituye una copia de seguridad completa. Mantén respaldos independientes de tus archivos importantes y protege la contraseña.

## 5. Verificación básica

- Tails arranca desde la memoria USB prevista.
- El escritorio se inicia correctamente.
- Si está configurado, el almacenamiento persistente se desbloquea con su contraseña.
- Un archivo de prueba sin datos privados, guardado en una ubicación persistente, sigue disponible después de reiniciar.

## Seguridad y alcance

Tails ayuda a reducir riesgos para la privacidad, pero **no garantiza el anonimato**. Esta guía independiente de BLACKARCH OPS es educativa y **no está afiliada ni respaldada por el proyecto Tails**. Sigue la [documentación oficial](https://tails.net/doc/) cuando difiera de este resumen.

**Referencias:** [Tails](https://tails.net/) · [Instalación](https://tails.net/install/) · [Documentación](https://tails.net/doc/)

## BLACKARCH OPS portfolio

[Main profile](https://github.com/Sylviomanuel-netizen) · [BlackArch-Android](https://github.com/Sylviomanuel-netizen/BlackArch-Android) · [RestlessOS-Moto-G-2025](https://github.com/Sylviomanuel-netizen/RestlessOS-Moto-G-2025) · [BlackArch-OPS-Dotfiles](https://github.com/Sylviomanuel-netizen/BlackArch-OPS-Dotfiles) · [GrapheneOS-Installation-Guide](https://github.com/Sylviomanuel-netizen/GrapheneOS-Installation-Guide) · [GrapheneOS-Privacy-Guide](https://github.com/Sylviomanuel-netizen/GrapheneOS-Privacy-Guide.) · [Whonix-Installation-Guide](https://github.com/Sylviomanuel-netizen/Whonix-Installation-Guide) · [BlackArch-Installation-Guide](https://github.com/Sylviomanuel-netizen/BlackArch-Installation-Guide) · [BlackArch-LUKS-Encryption](https://github.com/Sylviomanuel-netizen/BlackArch-LUKS-Encryption)

