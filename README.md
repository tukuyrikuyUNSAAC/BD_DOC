# Cifrado homomórfico y búsqueda cifrada

**Revisión sistemática del estado del arte y aplicación a la gestión tributaria municipal**

Trabajo del curso **Tópicos Avanzados en Base de Datos**
Doctorado en Ciencias de la Computación — Escuela de Posgrado, Universidad Nacional de San Antonio Abad del Cusco (UNSAAC)

- **Autor:** Rony Villafuerte Serna
- **Docente:** Dr. Javier Arturo Rozas Huacho
- **Fecha:** noviembre de 2026

---

## Demo interactiva

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1XYlndEv3VIOvM_Yj3FSY0TIf1cLpgM9y?usp=sharing)

El cuaderno está compartido en **modo lectura**. Para ejecutarlo o modificarlo:

1. Abrirlo con el botón anterior.
2. Usar **Archivo → Guardar una copia en Drive** para obtener una copia editable.
3. Ejecutar todo desde **Entorno de ejecución → Ejecutar todo**.

La primera celda instala la dependencia necesaria (`pip install phe`).

## Contenido del repositorio

| Carpeta | Descripción |
|---|---|
| `informe/` | Informe en LaTeX (`.tex`) y su versión compilada (`.pdf`). |
| `presentacion/` | Presentación en LaTeX/Beamer (`.tex`) y su versión compilada (`.pdf`). |
| `codigo/` | Cuaderno de la demo (`.ipynb`) con la búsqueda cifrada y la suma homomórfica. |

## ¿De qué trata la demo?

Un prototipo en Python que simula una oficina tributaria municipal con un servidor en la nube no confiable:

1. **Local:** se generan claves Paillier de 2048 bits, se calcula un token `HMAC-SHA256` por cada DNI y se cifran los montos (predial, arbitrios y mora).
2. **Nube:** el servidor localiza el registro comparando tokens y suma los montos cifrados, sin conocer claves ni valores reales.
3. **Terminal autorizada:** se descifra el resultado con la clave privada.

Biblioteca utilizada: [`phe`](https://github.com/data61/python-paillier) (Python Paillier Homomorphic Encryption).

## Compilar los documentos LaTeX

Subir los archivos `.tex` a [Overleaf](https://www.overleaf.com) y compilar con **pdfLaTeX**. No requieren archivos adicionales.
