# HOWTO

## How to create "ods-5.3.1.jar"

### Prerequisit
* JDK8(including idlj.exe)
* ods530.idl(including ASAM-ODS 6.0 Specification)

### Compile
```
> idlj.exe -f client ods530.idl
> javac org\asam\ods\*.java
> jar cfv ods-5.3.0.jar org\asam\ods\*.class
```

### Precompiled binary
* https://sourceforge.net/projects/openatfx/files/openatfx-0.6.5-jars.zip/download

## How to connect ODS server with Scala
### Create ODS session
```scala
import org.omg.CORBA._
import org.omg.CosNaming._
import org.asam.ods._

// Inatialize ORB
val args = new Array[String](0)
val props = System.getProperties()
val orb = ORB.init(args, props)

// Retrieve name service reference
val objRef = orb.string_to_object("corbaloc::1.2@localhost:2809/NameService")
val ncRef = NamingContextExtHelper.narrow(objRef)

// Retrieve factory from name service
val objFac = ncRef.resolve_str("MDM.ASAM-ODS")
val factory = AoFactoryHelper.narrow(objFac)

// Create ODS session
val session = factory.newSession("USER=sa, PASSWORD=sa")

// TOOD write your own code
println(session.getName())

// Close ODS session
session.close()
```
### Get Application Model
```scala
```
