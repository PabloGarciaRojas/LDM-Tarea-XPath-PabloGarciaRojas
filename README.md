LDM-Tarea-XPath-GarciaRojasPablo

Tenemos 2 archivos llamados CatalogoCloud uno XML y otro XSD, en la actividad nos pide cambiarle el nombre a recursos por lo que en el archivo XML tendremos que cambiar el nombre del enlace de ambos.

Reto 1: Filtrado por contenido y estado. El departamento de desarrollo necesita actualizar su bibliografía sobre diseño. Obtén los títulos de todos los recursos cuya categoría sea 'CSS' y que, además, estén marcados como disponibles (true).

En este, pongo dentro de recurso la categoría CSS ya que te pide esa y también que disponible sea true por lo que lo pongo con [] dentro de recurso.
RESULTADO:
[
	"Responsive Web Design with HTML5 and CSS",
	"CSS Secrets",
	"CSS The Definitive Guide",
	"Modern CSS with Tailwind"
]

Reto 2: Atributos y negaciones. No todos nuestros recursos son documentos estándar. Queremos identificar aquellos materiales que tienen un formato especial. Selecciona los ID (el atributo id) de todos los recursos cuyo formato no sea "PDF".
RESULTADO:

En este, uso @formato!= para que sean los recursos que no utilizan PDF por lo que es una expresión de negación.
RESULTADO:
"R001"

Reto 3: Manejo de múltiples nodos (Autores). La colaboración es clave en la ciencia. Localiza y muestra únicamente el nombre del primer autor de aquellos recursos que han sido publicados después del año 2015.

En este, añado dentro de recurso que el año sea mayor a 2015 con un > y que solamente muestre el primer autor de cada recurso.
RESULTADO:
[
	"Robie, J.",
	"Kay, M.",
	"WHATWG",
	"Atkins, T.",
	"ECMA International",
	"Ben Frain",
	"W3C",
	"Wright, A.",
	"W3C",
	"W3C",
	"Eric Meyer",
	"Noel Rappin"
]

Reto 4: Consultas de complejidad técnica (Nivel y Categoría). Buscamos material para un seminario avanzado de arquitectura de datos. Necesitamos los títulos de los recursos que pertenezcan a las categorías de "XPath" o "XSLT" y que tengan un nivel de dificultad de 5.

En este, he utilizado dentro de recursos categoria ya que te pide que sea XPATH o XSLT tambien he separado con parentesis lo otro que te pide que es que sea nivel 5.
RESULTADO:
[
	"XML Path Language (XPath) 3.1",
	"XSL Transformations (XSLT) Version 3.0",
	"XQuery 3.1: An XML Query Language",
	"Mastering XSLT 2.0"
]
