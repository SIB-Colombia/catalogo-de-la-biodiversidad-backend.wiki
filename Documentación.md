# Biodiversity Catalogue v2 API

Segunda versión del API para el Catálogo de la Biodiversidad 


## Introducción

Durante el desarrollo del Editor de fichas de especies (MAMUT) en el año 2015, se vió la necesidad de desarrollar conjuntamente un API para respaldar la creación, consulta y edición de las fichas ingresadas, que posteriormente serían visualizadas en nueva versión del Catálogo de Especies. Es así como se se creó el API Chigui, el cual sirve de back-end al editor Mamut. Este se encuentra en el repositorio [https://github.com/SIB-Colombia/chigui](https://github.com/SIB-Colombia/chigui "Chigui")

Con el propósito de implementar funcionalidades de validación de versiones de elementos del estandar Plinian Core, se creo la versión del API de este repositorio.

##Plinian Core
Es un estandar orientado al intercambio de información sobre especies. Tiene una estructura jerárquica, basado en conjunto de elementos donde se documenta diferentes tipos de datos relacionados con una especie. La base del estandar son varios archivos XML, donde se definen los esquemas de cada elemento. Para el SiB Colombia se definió un perfil donde sólo van a ser usados algunos elementos específicos. [AP_SIB-COLOMBIA_v3.2.1](AP_SIB-COLOMBIA_v3.2.1)

**Repositorio Plinian Core**

[https://github.com/tdwg/PlinianCore](https://github.com/tdwg/PlinianCore "Plinian Core GitHub")

**Documentación Plinian Core**

[https://github.com/tdwg/PlinianCore/wiki](https://github.com/tdwg/PlinianCore/wiki "Documentación Plinian Core")

Para la implementación del Editor de Fichas Mamut y Catálogo de Especies, se emplearon los siguientes elementos:

- Abstract
- AncillaryData
- AnnualCycles
- AssociatedParty
- Behavior
- CommonNamesAtomized
- DirectThreats
- Dispersal
- Distribution
- EcologicalSignificance
- EndemicAtomized
- EnvironmentalEnvelope
- Feeding
- FullDescription
- Habitats
- Hierarchy
- IdentificationKeys
- Interactions
- Invasiveness
- Legislation
- LifeCycle
- LifeForm
- Migratory
- MolecularData
- MoreInformation
- PopulationBiology
- References
- Reproduction
- SynonymsAtomized
- TaxonRecordName
- Territory
- ThreatStatus
- UsesManagementAndConservation

##Implementación del Plinian Core en el API (Modelo de datos)
En el momento de desarrollo del API, se quería implementar dos caracteristicas importantes: Manejo de cada elemento del Plinian core como un documento independiente, siendo la ficha de especie, el conjunto de todos los elementos; y el manejo de versiones para cada elemento. Después de un estudio del perfil para el SiB, se estableció el uso de base de datos MongoDB, donde los docuemntos serían las fichas y sus elementos en formato JSON. A continuación se explican las colecciones y documentos.

###Colección RecordVersion
Esta colección establece la relación entre una ficha, y el conjunto de elementos que la componen con sus respectivas versiones. El documento contiene el ID de la ficha (Un objectID) y una serie de arreglos por cada elemento del plinian, donde se guardan los IDs(también ObjectID) de las versiones pertenecientes a esta ficha. 
![](http://RecordVersion.jpg) 
Los nombres de los arreglos en un documento de RecordVersion sigue el patrón **elementNameVersion** donde elementName hace referencia al nombre del elemento, con la primera letra en minuscula. En la imagen se puede ver varios arreglos con nombre para elementos como endemicAtomizedVersion, ancillaryDataVersion, legislationVersion, por nombrar algunos. El número de elementos en cada arreglo establece el número de versiones así para un arreglo vacio no existe versiones de respectivo elemento para la ficha, si el arreglo tiene 2 elementos, tiene dos versiones.

###Colección Record
Esta colección guarda la versión de la ficha formada por los subdocumentos de las versiones aceptadas en uso de cada elemento, así como algunos campos de los elementos de consulta frecuente (como por ejemplo la imagen principal de la ficha). El ID de cada documento de esta colección debe ser igual al correspondiente documento en la colección RecordVersion

Los elementos de la ficha están nombrados siguiendo el patrón **elementNameApprovedInUse** donde elementName hace referencia al nombre del elemento, con la primera letra en minuscula.
![](http://RecordVersion.jpg)

En la imagen podemos ver por ejemplo en el documento, la última version aceptada del elemento taxonRecordName (taxonRecordNameApprovesInUse).

###Colecciones ElementNameVersion
Son las que guardan las versiones de cada elemento para todas las fichas. El nombre de la colección sigue el patrón **ElementNameVersion**. 
![](http://RecordVersion.jpg)
En cada documento de una colección de ElementNameVersion, se guarda en un conjunto de campos, metadatos referentes a la creación del elemento

- version: El número de la versión del elemento
- id_record: El ID (ObjectID) de la ficha a la cual pertenece el elemento
- id_user: El correo electrónico del usuario que creó el elemento
- state: El estado del elemento. Este puede tener tres posible valores: **to_review** cuando la versión del elemento ha sido creado, pero no ha sido revisado por el curador; **approved_in_use** cuando la versión ha sido establecida por el curador como la que se va a usar en la ficha y **approved** cuando la versión ya no es la usada en la ficha. 

### Prerrequisitos

Al ser una herramienta desarrollada con Java, es necesario tener instalado JavaSE u OpenJDK. Específicamente es necesario tener instalado.

* Java 7 o superior
* Maven 
* Apache Tomcat 7 o superior


### Instalación

A continuación se explicará la instalación en entorno de desarrollo.


#### Clonar el repositorio desde Github
El código del IPT tal como es publicado por GBIF se encuentra en el repositorio 
[https://github.com/gbif/ipt](https://github.com/gbif/ipt "IPT GBIF") 

Las versiones de los diferentes releases se encuentran en los tags del repositorio, para ver como modificar una versión en específicos mirar [Cómo descargar un tag específico](https://stackoverflow.com/questions/791959/download-a-specific-tag-with-git "Cómo descargar un tag específico") 

El código con las modificaciones del IPT se encuentran en el repositorio de GitHub en el branch master
[https://github.com/SIB-Colombia/ipt](https://github.com/SIB-Colombia/ipt "IPT SiB Colombia")

```
git clone https://github.com/SIB-Colombia/ipt.git
```

Se pasa a la carpeta del ipt

```
cd ipt
```

Para poder abrir el código del IPT en Eclipse IDE, es necesario generar los archivos del proyecto de eclipse

```
mvn eclipse:eclipse
```

Teniendo en cuenta que se debe tener instalado maven, a continución se instalan las librerias (En caso de seguir presentando fallas, se debe contactar a los desarrolladores de GBIF). 

```
mvn install
```

Si se presenta error, se deben instalar las librerias sin correr las pruebas unitarias


```
mvn install -Dmaven.test.skip=true
```



Ya con esto es posible abrir el proyecto en eclipse.

Para correr el IPT en un servidor de pruebas Jetty (el cual está viene incluido en las librerias instaladas del IPT ) se debe correr el siguiente comando

```
mvn
```

Una vez el servidor Jetty suba el IPT, puede ser accedido en la URL **localhots:8080**



## Despliegue en producción

Con el código del IPT (ya sea el descargado de los repositorios o modificado por el desarrallador), se debe generar un achivo .war donde estará contenido el codigo y las librerias necesarias para correr el IPT.

```
mvn package -Dmaven.test.skip=true
```

Esto debe generar un .war en la carpeta

Despues, en un servidor apache en el carpeta webapps, se debe poner el .war generado.

De acuerdo a la versión del servidor Tomcat, es necesario redireccionar la salida por el puerto 8080; que es el puerto por defecto del IPT; al puerto 80

```
iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 8080
```

##Instancias IPT´s SiB Colombia en Amazon EC2
Actualmente el SiB Colombia tiene todas sus instancias de IPT desplegadas en una máquina ----- con las siguientes características





## Built With

* [Dropwizard](http://www.dropwizard.io/1.0.2/docs/) - The web framework used
* [Maven](https://maven.apache.org/) - Dependency Management
* [ROME](https://rometools.github.io/rome/) - Used to generate RSS Feeds

## Contributing

Please read [CONTRIBUTING.md](https://gist.github.com/PurpleBooth/b24679402957c63ec426) for details on our code of conduct, and the process for submitting pull requests to us.

## Versioning

We use [SemVer](http://semver.org/) for versioning. For the versions available, see the [tags on this repository](https://github.com/your/project/tags). 

## Authors

* **Billie Thompson** - *Initial work* - [PurpleBooth](https://github.com/PurpleBooth)

See also the list of [contributors](https://github.com/your/project/contributors) who participated in this project.

## License

This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details

## Acknowledgments

* Hat tip to anyone who's code was used
* Inspiration
* etc




