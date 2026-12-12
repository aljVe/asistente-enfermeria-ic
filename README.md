# Asistente de Enfermería para Insuficiencia Cardíaca

![Versión](https://img.shields.io/badge/versión-1.2-blue)
![Licencia](https://img.shields.io/badge/licencia-MIT-green)

> **Prototipo.** No es un producto sanitario. Para su desarrollo no se utilizaron datos reales de pacientes.

Aplicación de escritorio diseñada para facilitar el seguimiento telefónico de pacientes con insuficiencia cardíaca por parte del personal de enfermería. Esta herramienta permite estructurar las consultas y generar informes estandarizados.

## Características principales

- **Formulario por secciones**: situación actual, autocuidados, signos de alarma y tratamiento, en el orden de la llamada.
- **Preguntas cerradas Sí/No/No sabe**: recogen de forma homogénea los signos de alarma y la adherencia.
- **Generación automática de informes**: Creación de informes estandarizados en formato de texto.
- **Exportación sencilla**: Opciones para copiar al portapapeles o guardar como archivo de texto.

## Capturas de pantalla

![Formulario de consulta telefónica](docs/img/captura_formulario.png)

*Captura tomada en Linux; en Windows el aspecto de los controles varía ligeramente.*

## Requisitos para su ejecución con Python

- Python 3.6 o superior
- Tkinter (incluido en la mayoría de instalaciones de Python)

## Instalación

1. Clone este repositorio:
   ```
   git clone https://github.com/aljVe/asistente-enfermeria-ic.git
   ```

2. Navegue al directorio del proyecto:
   ```
   cd asistente-enfermeria-ic
   ```

3. Ejecute la aplicación:
   ```
   python Asistente_Enfermeria_IC_v_1_2.py
   ```

## Instalación de ejecutable

1. Descargue el archivo `Asistente_Enfermeria_IC_v_1_2.exe` de este repositorio.
2. Ejecútelo; no requiere instalación (solo Windows).

## Uso

1. Complete los campos en cada sección del formulario durante la consulta telefónica.
2. Utilice los botones de radio para las preguntas de Sí/No/No Sabe.
3. Añada observaciones en el campo de texto correspondiente.
4. Haga clic en "Crear Informe" para generar un informe estructurado.
5. Puede copiar el informe al portapapeles o guardarlo como archivo de texto en el escritorio.

## Estructura del proyecto

```
asistente-enfermeria-ic/
│
├── Asistente_Enfermeria_IC_v_1_2.py    # Aplicación principal
├── README.md                           # Este documento
├── LICENSE                             # Documento de licencia
├── CONTRIBUTING.md                     # Guía para contribuciones
└── docs/                               # Documentación adicional
    ├── manual_usuario.md               # Manual de usuario detallado
    ├── guia_desarrollo.md              # Guía para desarrolladores
    └── img/                            # Capturas de pantalla
```

## Aviso legal

Esta aplicación está destinada a ser una herramienta de apoyo para profesionales sanitarios y no sustituye el juicio clínico profesional. No realiza diagnósticos ni recomienda tratamientos. Actúa únicamente en local por lo que en ningún momento se comparte información. Los autores no se responsabilizan del uso indebido o las consecuencias derivadas de la utilización de este software. Todo resultado debe ser supervisado por el personal sanitario correspondiente. Consulte el archivo LICENSE para más información.

## Contribuir

Si desea contribuir a este proyecto, por favor consulte el archivo [CONTRIBUTING.md](CONTRIBUTING.md) para conocer nuestras pautas.

## Autor

- Alejandro Venegas Robles - [Contacto](mailto:alejandro2196vr@gmail.com)

## Licencia

Este proyecto está licenciado bajo los términos de la Licencia MIT - vea el archivo [LICENSE](LICENSE) para más detalles.