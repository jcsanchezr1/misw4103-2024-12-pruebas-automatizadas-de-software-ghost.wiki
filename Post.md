## Escenarios Post

### Escenario 1:Creación y visualización de un tag de manera exitosa, visualización en un post creation:
	GIVEN un usuario admin logueado en Ghost
	WHEN navega en la sección de tags
	AND selecciona la opción de crear tag "new tag" 
	AND inserta la información permitida - campo nombre con un nombre "Tag1"
	AND guarda la información del tag creado con la opción guardar
	THEN El botón de new tag cambia a "SAVED"
	AND el tag se encuentra en la lista de tags creados - tag "Tag1" en la lista
	AND Al ir al post creation, es posible agregar el tag a un nuevo post  - Agregar el "Tag1"
	AND el tag "Tag1" se encuentra en la sección de Post settings - tags del post
