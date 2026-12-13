# AduanaSim

![AduanaSim](public/images/agnes.jpg)

## ¿Qué es AduanaSim?

AduanaSim es una aplicación web para capturar, organizar y revisar documentos relacionados con operaciones aduaneras. Sus módulos permiten trabajar con pedimentos tradicionales y simplificados, Comprobantes de Valor Electrónico (COVE) y Documentos de Operación para Despacho Aduanero (DODA).

La aplicación organiza el trabajo por roles y permite que un capturista prepare documentos, los envíe a revisión y atienda las observaciones de un agente. Los cambios de estado quedan registrados en el historial del documento.

## ¿Cómo funciona?

```mermaid
flowchart LR
    C[Capturista] --> D[Captura pedimento, COVE o DODA]
    D --> B{Estado del documento}
    B -->|Guardar| BOR[Borrador]
    B -->|Enviar| E[Enviado a revisión]
    E --> A[Agente revisa]
    A -->|Validar| V[Validado]
    A -->|Devolver con observaciones| R[Devuelto]
    R --> C
    AD[Administrador] --> U[Usuarios y departamentos]
    U --> C
    U --> A
```

Los documentos se pueden relacionar entre sí: por ejemplo, un COVE puede asociarse a un pedimento y un DODA puede agrupar varios pedimentos. Según el módulo, también se generan representaciones en PDF.

## Roles principales

- **Capturista:** crea y edita sus borradores, prepara documentos y los envía a revisión.
- **Agente:** organiza departamentos y capturistas, revisa los documentos asignados, los valida o los devuelve con observaciones.
- **Administrador:** gestiona usuarios y puede supervisar la operación.

## Componentes del sistema

```mermaid
flowchart TB
    WEB[ navegador web ] --> LARAVEL[Aplicación Laravel 13]
    LARAVEL --> AUTH[Autenticación y permisos por rol]
    LARAVEL --> DOCS[Pedimentos · COVE · DODA]
    LARAVEL --> DB[(Base de datos MySQL o MariaDB)]
    LARAVEL --> PDF[Documentos PDF]
    WEB --> UI[Interfaz Blade, JavaScript y Vite]
    UI --> LARAVEL
```

La aplicación está construida con Laravel, PHP, Blade y Vite. MySQL/MariaDB almacena usuarios, departamentos, documentos y eventos de revisión. Los permisos y la visibilidad de los documentos dependen del rol y de la asignación del usuario.

> AduanaSim es una herramienta de apoyo y práctica; no sustituye los sistemas, criterios ni validaciones oficiales de las autoridades aduaneras.

## Guías

- [Instalación general](InstalacionGlobal.md)
- [Instalación en Windows y consideraciones para Windows 7](InstalacionWindows.md)
- [Instalación en Linux Mint y Ubuntu](InstalacionLinux.md)
- [Errores comunes y cómo mitigarlos](Error.md)
