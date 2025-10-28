# Sociograma DAW — “Quién se sienta contigo”

**Módulo:** MP07 · Desenvolupament web en entorn servidor  
**Práctica 2**

---

## Descripción

Esta práctica consiste en crear una aplicación web en PHP que recoge información sobre las relaciones entre los alumnos de clase utilizando un formulario.  
Los datos se guardan en un archivo JSON.

---

## Objetivos

- Insertar código PHP dentro de HTML.
- Procesar formularios con método **POST**.
- Validar los datos desde el servidor.
- Guardar la información en formato **JSON**.
- Mostrar mensajes de error o confirmación.
- Organizar el código con includes (`header.php`, `footer.php`, `functions.php`).

---

## Funcionamiento

1. El usuario completa el formulario en **index.php**.  
2. Al enviarlo, **process.php** valida los campos.  
3. Si hay errores, se muestran y el formulario mantiene los valores escritos.  
4. Si todo está correcto, los datos se guardan en **data/sociograma.json**.  
5. Se muestra un mensaje de confirmación.

---

## Instalación

1. Copia la carpeta `sociograma/` en el directorio del servidor local (por ejemplo, `htdocs` en XAMPP).  
2. Inicia el servidor Apache.  
3. Abre en el navegador:


---

## Aprendizajes clave

- Validación de formularios en el servidor.  
- Rehidratación de campos tras error.  
- Almacenamiento de datos en JSON.  
- Separación del código en diferentes archivos PHP.  
- Mejora de la usabilidad del formulario.



https://github.com/T00MMYY/Practica-2.git