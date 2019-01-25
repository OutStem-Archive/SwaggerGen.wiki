# Resources

Creating an annotation:
https://dzone.com/articles/creating-custom-annotations-in-java

Useful JavaDocs:
https://docs.oracle.com/javase/8/docs/api/java/lang/Class.html
https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Method.html

# General Solution

## Mock Endpoint

By mocking the structure of an OSGi endpoint, it was possible to test the annotations without having to implement one. The annotation usage can be seen here.
```
@SwaggerGeneratorEndpoint(
	url="/base/endpoint",
	method=MockHttpMethod.POST,
	description="Serverlet Description",
	headers={"Content-Type=application/json"},
	body=ExampleBody.class,
	responses= {
		"200:OK:" + Constants.RESOURCES + "ExampleBodyOutput",
		"400:Bad Request",
		"403:Not Authorized" // No Response Body
	},
	scheme=MockHttpScheme.HTTP
)
protected static final void doPost(MockSlingServerletRequest request, MockSlingServerletResponse resp) {
	// Implementation not important.
}
```

## Resource Object

This is an example of a resource object. This object will ideally existing in the form of a JSON/XML serilizer/deserializer, but may need to be created for documentation only. These classes specify the form of the body of the call and the response.
```
public class ExampleBody {

	@SwaggerBody("body_1")
	public String body1;

	@SwaggerBody("body2")
	public String body2;

	@SwaggerBody()
	public ExampleNested body3;
	
}
```
## Annotation Interface

This interface contains a method for each of the fields. Non-required fields have default specified. They must return a primitive type or a 1-dimensional array there of.
```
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
```

## Annotation Implementation

Finally, we have the method that will implement the functionality of the annotation. Later this method will loop through all classes that have a another annotation, but for the purposes to the research, a class name is simply passed in.

```
package generator;

import java.lang.reflect.Field;
import java.lang.reflect.Method;

import annotation.SwaggerBody;
import annotation.SwaggerGeneratorEndpoint;

public class SwaggerGenerator {

	public static void generateSwagger(String className) throws ClassNotFoundException {
		Class<?> klass = Class.forName(className);
		Method[] methodes = klass.getDeclaredMethods();
		for (Method method : methodes) {
			SwaggerGeneratorEndpoint annotation = method.getAnnotation(SwaggerGeneratorEndpoint.class);
			if (annotation != null) {
				System.out.println("-- Parsing new annotated method: " + method.getName() + " --");
				printField("URL", annotation.url());
				printField("Method", annotation.method());
				printField("Summary", annotation.description());
				printListField("Headers", annotation.headers());
				generateBody(annotation.body().getName());
				generaterResponses(annotation.responses());
				printListField("Parameters", annotation.responses());
				printField("Scheme", annotation.scheme());
			}
		}
	}

	private static void generateBody(String bodyClass) throws ClassNotFoundException {
		generateBody(bodyClass, "");
	}

	private static void generateBody(String bodyClass, String justify) throws ClassNotFoundException {
		System.out.println(justify + "Body:");
		Class<?> klass = Class.forName(bodyClass);
		Field[] fields = klass.getFields();
		for (Field field : fields) {
			SwaggerBody annotation = field.getAnnotation(SwaggerBody.class);
			if (annotation != null) {
				printField(
						("".contentEquals(annotation.value()) ? field.getName() : annotation.value()), 
						field.getType().getTypeName(),
						justify + "\t");
			}
		}
	}

	private static void generaterResponses(String[] bodies) throws ClassNotFoundException {
		System.out.println("Responses:");
		for (String body : bodies) {
			String[] bodyTokens = body.split(":");
			printField("Status Code", bodyTokens[0], "\t");
			printField("Description", bodyTokens[1], "\t");
			if (bodyTokens.length == 3) {
				generateBody(bodyTokens[2], "\t");
			}
		}
	}

	private static void printField(String field, String value) {
		System.out.println(field + ": " + (value != null ? value : "null"));
	}

	private static void printField(String field, String value, String justify) {
		System.out.println(justify + field + ": " + (value != null ? value : "null"));
	}

	private static void printListField(String field, String[] values) {
		System.out.println(field + ":");
		for (String value : values) {
			System.out.println("\t" + value);
		}
	}
}
```

The main method calls `generateSwagger("SwaggerGeneratorEndpoint")` and this is the printed result:
```
-- Parsing new annotated method: doPost --
URL: /base/endpoint
Method: POST
Summary: Serverlet Description
Headers:
	Content-Type=application/json
Body:
	body_1: java.lang.String
	body2: java.lang.String
	body3: resource.ExampleNested
Responses:
	Status Code: 200
	Description: OK
	Body:
		body_1: java.lang.String
		body2: java.lang.String
		body3: resource.ExampleNested
	Status Code: 400
	Description: Bad Request
	Status Code: 403
	Description: Not Authorized
Parameters:
	200:OK:resource.ExampleBodyOutput
	400:Bad Request
	403:Not Authorized
Scheme: HTTP
```
