# Welcome to the dumbcrud wiki! :wave: 

This is just an example of a simple way to create an HTTP server that expose a REST endpoint in Java.
It is not suited for production, just for testing purpose

## Installation
### With maven

In your `pom.xml`, in the dependency section add:
```xml
<dependency>
            <groupId>fr.anthonyquere</groupId>
            <artifactId>dumbcrud</artifactId>
            <version>1.0-SNAPSHOT</version>
</dependency>
```

:warning: Be sure to replace 1.0-SNAPSHOT with the version that you want.


## Usage
### 1. Define a Domain class
```java

class Tea {
    private String name;
    private String type;

    // Add your getters and setters
}

```
:warning: If you defined a constructor in your domain, you must also add a constructor with no parameters!!!

:left_speech_bubble: You can also use a java record

### 2. Define your provider:

```java
class TeaProvider implements CrudProvider<Tea>() {
            @Override
            public void add(Tea tea) throws Exception {
                // Add your logic to create your domain
            }

            @Override
            public List<Tea> list() throws Exception {
                // Add your logic to return a list of your domain class
                return List.of();
            }
        }
```

### 3. Create your server
```java
var provider = new TeaProvider();
new DummyCrudEndpoint<Tea>("teas", provider, Tea.class).run(8888);
```

Here we have 4 elements:
- `"teas"`, the name of our crud endpoint, the endpoint will be available at `localhost:8080/teas
- `provider`, the name of our crud endpoint
- `Tea.class`, this is very important, just put your domain class, followed by `.class` as above.
- `8888`, the port where your server is listening

:warning: After this, the program will not continue unless it is not the main Thread (but unless you have a very specific configuration, it should be fine)

## Test your endpoint

:warning: Make sure to change the port if needed

:left_speech_bubble: The name of the fields are the same as the name of the attribute of your object (thanks to Jackson and a bit of reflection)

### With `.http` files in intellij
Create a file ending in `.http` in your project and add this content:
```http

GET http://localhost:8888/teas

###

POST http://localhost:8888/teas
Content-Type: application/json

{
  "name": "My name",
  "type": "My type"
}
```

### With `curl`

```bash
# List all
curl http://localhost:8888/teas

# Create
curl -X POST http://localhost:8888/teas \ 
-H "Content-Type: application/json" \ 
-d '{"name":"My tea","type":"My type"}'

```
