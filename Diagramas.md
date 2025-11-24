# Diagramas

[← Volver al Índice](Home)

---

## Diagrama de Arquitectura

<div align="center">
<img src="https://github.com/Jos3LuisV/-rbol-geneal-gico/blob/main/wiki_im%C3%A1genes/diagramaarqui_completo.png" alt="Diagrama de Arquitectura" width="900">

Figura 1: Arquitectura de Árbol genealógico 
</div>


## Flujo de Datos y Componentes

###  1.	Gestión de Miembros Familiares

<div align="center">
<img src="https://github.com/Jos3LuisV/-rbol-geneal-gico/blob/main/wiki_im%C3%A1genes/diagramaarqui_1.png" alt="Diagrama de Arquitectura" width="600">


Figura 2: Diagrama de gestión de Miembros Familiares 
</div>


El proceso comienza cuando el usuario interactúa con la interfaz gráfica para agregar un nuevo miembro familiar. El FamilyMemberManager recibe los datos ingresados y realiza validaciones completas de todos los campos obligatorios. Si algún campo es inválido, se muestra un mensaje de error al usuario. Cuando todos los datos son válidos, se crea una nueva instancia de FamilyMember con toda la información proporcionada: nombre, cédula, coordenadas de residencia, fecha de nacimiento, edad, rol familiar y estado vital. Este nuevo miembro se envía al FamilyDataManager para su almacenamiento permanente en las estructuras de datos centralizadas. Simultáneamente, el ProfileDataTransporter se prepara para posibles transferencias futuras entre escenas. El sistema procede a actualizar el mapa mundial, dibujando un nuevo icono en la posición geográfica correspondiente a las coordenadas del miembro. Basándose en el rol familiar asignado, se calculan automáticamente las conexiones con otros miembros existentes y se dibujan las líneas de relación en el mapa. Finalmente, se calculan y muestran las distancias entre el nuevo miembro y sus conexiones, actualizando toda la interfaz de usuario.


### 2.	Navegación entre Escenas

<div align="center">
<img src="https://github.com/Jos3LuisV/-rbol-geneal-gico/blob/main/wiki_im%C3%A1genes/diagramaarqui_2.png" alt="Diagrama de Arquitectura" width="600">


Figura 3: Diagrama de navegación entre Escenas
</div>


El sistema utiliza tres escenas principales que se comunican entre sí mediante un sistema de transferencia de datos. La escena de Juego actúa como escena principal, conteniendo el FamilyMemberManager y el mapa interactivo completo. Cuando un usuario hace clic en un miembro del mapa, se activa el ProfileDataTransporter que almacena temporalmente el ID del miembro seleccionado y carga la escena de Perfil. En esta escena, el ProfileManager recupera los datos completos del miembro usando el ID almacenado y los presenta en una interfaz detallada. Al hacer clic en el botón de estadísticas, el sistema carga la escena de Estadísticas donde el StatisticsManager accede directamente al FamilyDataManager para obtener todos los miembros y realizar los cálculos necesarios. Ambas escenas secundarias (Perfil y Estadísticas) incluyen botones de regreso que devuelven al usuario a la escena principal de Juego.

### 3.	Cálculo de Estadísticas:
<div align="center">
<img src="https://github.com/Jos3LuisV/-rbol-geneal-gico/blob/main/wiki_im%C3%A1genes/diagramaarqui_3.png" alt="Diagrama de Arquitectura" width="600">


Figura 4: Diagrama de cálculo de estadísticas
</div>
Al iniciar la escena de estadísticas, el StatisticsManager solicita inmediatamente al FamilyDataManager la lista completa de miembros familiares. Si no se pueden obtener los miembros o hay menos de 2, se muestra un mensaje de error apropiado. Con la lista de miembros, el sistema procede a calcular todas las distancias entre pares conectados. Para cada miembro, se recorren sus connectedMemberIds y para cada conexión válida, se calcula la distancia utilizando el método ConvertCoordinatesToMapPosition para transformar las coordenadas geográficas en posiciones de píxeles en el mapa, seguido del cálculo de distancia euclidiana con Vector2.Distance. Todas las distancias calculadas se almacenan en una lista de objetos FamilyDistance. Una vez completados todos los cálculos, se procesan las estadísticas: la pareja más lejana se encuentra ordenando descendentemente por distancia y tomando el primer elemento; más cercano ordenando ascendentemente; y la distancia promedio se calcula con el método Average de LINQ. Los resultados finales se formatean y muestran en los elementos de texto de la interfaz.

### 4.	Flujo de Sistema de Coordenadas y Mapa:
<div align="center">
<img src="https://github.com/Jos3LuisV/-rbol-geneal-gico/blob/main/wiki_im%C3%A1genes/diagramaarqui_4.png" alt="Diagrama de Arquitectura" width="600">


Figura 5: Diagrama de cálculo de estadísticas
</div>
El sistema transforma coordenadas geográficas reales (latitud, longitud) en posiciones de píxeles en el mapa mediante el método ConvertCoordinatesToMapPosition. Este proceso normaliza las coordenadas dentro de rangos predefinidos (latitud: 35.5-150.75, longitud: 139.65-330.5) calculando porcentajes horizontales y verticales. Se aplican márgenes asimétricos al mapa (650px izquierda, 200px arriba, 50px abajo) para posicionar correctamente los iconos dentro del área visible. La posición final en píxeles se calcula considerando el ancho y alto usable del mapa, resultando en coordenadas del sistema de UI de Unity.

## Diagrama de clases

<div align="center">
<img src="https://github.com/Jos3LuisV/-rbol-geneal-gico/blob/main/wiki_im%C3%A1genes/diagramadeclases.png" width="900">


Figura 6: Diagrama de clases
</div>

En el diagrama de clases se puede apreciar el sistema se estructura alrededor de FamilyMember, la clase central que almacena todos los datos de cada familiar: información personal, coordenadas geográficas, rol familiar y conexiones con otros miembros. Esta entidad representa el núcleo de datos del árbol genealógico. La lógica de gestión recae en tres managers principales: FamilyMemberManager coordina las operaciones centrales como agregar miembros y dibujar conexiones; StatisticsManager se especializa en cálculos de distancias y proximidad; y ProfileManager maneja la visualización de perfiles individuales. Cada manager tiene responsabilidades específicas y bien delimitadas. El sistema emplea dos gestores de datos con patrón singleton: FamilyDataManager para el almacenamiento centralizado de todos los miembros, y ProfileDataTransporter para transferir datos entre escenas durante la navegación. Estas clases garantizan la persistencia y consistencia de la información en toda la aplicación. Las estructuras auxiliares FamilyDistance y Location complementan el modelo, mientras que el enumeration FamilyRole define los roles familiares disponibles. Esta arquitectura permite una clara separación de concerns, donde cada componente se especializa en una funcionalidad específica del sistema genealógico completo.
