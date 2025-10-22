# Presentación sobre Publicaciones Científicas

Este proyecto contiene una presentación en formato Beamer sobre el tema de las publicaciones científicas. A continuación, se detallan los archivos y su propósito dentro del proyecto.

## Estructura del Proyecto

```
presentacion-publicaciones-cientificas
├── slides
│   ├── main.tex               # Punto de entrada de la presentación.
│   ├── preamble.tex           # Configuración inicial del documento.
│   ├── sections               # Secciones de la presentación.
│   │   ├── 01-introduccion.tex # Introducción al tema.
│   │   ├── 02-contexto.tex     # Contexto y relevancia.
│   │   ├── 03-metodologia.tex   # Metodología utilizada.
│   │   ├── 04-resultados.tex    # Resultados obtenidos.
│   │   └── 05-conclusiones.tex  # Conclusiones de la presentación.
│   └── appendix                # Material complementario.
│       └── appendix.tex        # Información adicional.
├── bib
│   └── references.bib         # Bibliografía en formato BibTeX.
├── styles
│   └── custom-theme.sty       # Estilo personalizado para la presentación.
├── Makefile                   # Automatiza la compilación del documento.
├── latexmkrc                  # Configuraciones para latexmk.
├── .gitignore                 # Archivos a ignorar por Git.
└── README.md                  # Documentación del proyecto.
```

## Instrucciones para Compilar

Para compilar la presentación, puedes utilizar el `Makefile` incluido en el proyecto. Simplemente ejecuta el siguiente comando en la terminal:

```
make
```

Esto generará el archivo PDF de la presentación en la carpeta `slides`.

## Requisitos

Asegúrate de tener instalado LaTeX y los paquetes necesarios para compilar documentos Beamer. Puedes utilizar distribuciones como TeX Live o MiKTeX.

## Contribuciones

Si deseas contribuir a este proyecto, siéntete libre de hacer un fork y enviar un pull request con tus mejoras o correcciones.

## Licencia

Este proyecto está bajo la Licencia MIT.