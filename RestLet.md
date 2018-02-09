## Install
+ Example
```
import org.restlet.Server;
import org.restlet.data.Protocol;
import org.restlet.resource.Get;
import org.restlet.resource.ServerResource;

/**
 * Created by rombk on 09/02/2018.
 */
public class FirstServerResource extends ServerResource {

    public static void main(String[] args) throws Exception {
        // Create the HTTP server and listen on port 9999
        new Server(Protocol.HTTP, 9999, FirstServerResource.class).start();
    }

    @Get
    public String toString() {
        return "hello, world";
    }
}
```
+ Download Restlet
https://mvnrepository.com/artifact/org.restlet.jee/org.restlet/2.1.1
## Ref
+ https://dzone.com/articles/restlet-framework-hello-world
+ https://restlet.com/open-source/documentation/user-guide/2.3/introduction/first-steps/first-server