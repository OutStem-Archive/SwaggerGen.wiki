# Resources

Creating an annotation:
https://dzone.com/articles/creating-custom-annotations-in-java

Useful JavaDocs:
https://docs.oracle.com/javase/8/docs/api/java/lang/Class.html
https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Method.html

# General Solution

## Mock Endpoint

By mocking the structure of an OSGi endpoint, it was possible to test the annotations without having to implement one. The annotation usage can be seen here.

`
package endpoint;
import annotation.SwaggerGeneratorEndpoint;
import constant.Constants;
import constant.MockHttpMethod;
import constant.MockHttpScheme;
import resource.ExampleBody;
import service.MockComponent;
import service.MockOSGiAnnotations;
import service.MockService;
import service.MockSlingServerletRequest;
import service.MockSlingServerletResponse;

@MockComponent(service=MockService.class,
property = {
	Constants.SERVICE_DESCRIPTION + "Serverlet Description",
	MockOSGiAnnotations.ServletMethods + "=" + MockHttpMethod.POST,
	MockOSGiAnnotations.ServletPaths + "=/base/endpoint"
})
public class MockOsgiEndpoint {

	@SwaggerGeneratorEndpoint(
		url="/base/endpoint",
		method=MockHttpMethod.POST,
		description="Serverlet Description",
		headers={"Content-Type=application/json"},
		body=ExampleBody.class,
		responses= {
			"200:OK:ExampleBodyOutput",
			"400:Bad Request:ExampleError",
			"403:Not Authorized" // No Response Body
		},
		scheme=MockHttpScheme.HTTP
	)
	protected static final void doPost(MockSlingServerletRequest request, MockSlingServerletResponse resp) {
		// Implementation not important.
	}
}
`

## Resource Object

This is an example of a resource object. This object will ideally existing in the form of a JSON/XML serilizer/deserializer, but may need to be created for documentation only. These classes specify the form of the body of the call and the response.
`
public class ExampleBody {

	@SwaggerBody("body_1")
	public String body1;

	@SwaggerBody("body2")
	public String body2;

	@SwaggerBody()
	public ExampleNested body3;
	
}
`

## Annotation Interface

This interface contains a method for each of the fields. Non-required fields have default specified. They must return a primitive type or a 1-dimensional array there of.
`
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface SwaggerGeneratorEndpoint {

	String url();
	String method();
	String description();
	String[] headers() default {};
	Class<?> body() default BlankClass.class;
	String[] responses();
	String[] parameters() default {};
	String scheme() default "HTTP";

}

class BlankClass {
}
`

## Annotation Implementation

Finally, we have the method that will implement the functionality of the annotation. Later this method will loop through all classes that have a another annotation, but for the purposes to the research, a class name is simply passed in.

`
public class SwaggerGenerator {

	public static void generateSwagger(String className) throws ClassNotFoundException {
		Class<?> klass = Class.forName(className);
		System.out.println(klass.getName());
		Method[] methodes = klass.getDeclaredMethods();
		for (Method method : methodes) {
			SwaggerGeneratorEndpoint annotation = method.getAnnotation(SwaggerGeneratorEndpoint.class);
			if(annotation != null) {
				System.out.println("-- Parsing new annotated method: " + method.getName() + " --");
				printField("URL", annotation.url());
				printField("Method", annotation.method());
				printField("Summary", annotation.description());
				printListField("Headers", annotation.headers());
				printField("Body", annotation.body().getName());
				printListField("Responses", annotation.responses());
				printListField("Parameters", annotation.responses());
				printField("Body", annotation.scheme());
			}
		}
	}
	
	private static void printField(String field, String value) {
		System.out.println(field + ": " + (value != null ? value : "null"));
	}
	
	private static void printListField(String field, String[] values) {
		System.out.println(field + ":");
		for(String value : values) {
			System.out.println("\t" + value);
		}
	}
}
`

The main method calls `generateSwagger("SwaggerGeneratorEndpoint")` and this is the printed result:
`
endpoint.MockOsgiEndpoint
-- Parsing new annotated method: doPost --
URL: /base/endpoint
Method: POST
Summary: Serverlet Description
Headers:
	Content-Type=application/json
Body: resource.ExampleBody
Responses:
	200:OK:ExampleBodyOutput
	400:Bad Request:ExampleError
	403:Not Authorized
Parameters:
	200:OK:ExampleBodyOutput
	400:Bad Request:ExampleError
	403:Not Authorized
Body: HTTP
`

In this result, the body is not being printed. This part still needs to be implemented.
