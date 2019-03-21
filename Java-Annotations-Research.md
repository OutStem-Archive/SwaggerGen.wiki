# Resources

Creating an annotation:
[Creating Custom Annotations in Java](https://dzone.com/articles/creating-custom-annotations-in-java)

Useful JavaDocs:
* [Annotation](https://docs.oracle.com/javase/8/docs/api/java/lang/annotation/Annotation.html)
* [Class](https://docs.oracle.com/javase/8/docs/api/java/lang/Class.html)
* [Method](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Method.html)

# General Solution

## Annotation Interface

This interface contains a method for each of the fields. Non-required fields have default specified. They must return a primitive type or a 1-dimensional array there of. Here is a sample of what the @SwaggerGeneratorEndpoint annotation make look like: 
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

Finally, we have the method that will implement the functionality of the annotation. This method is implemented as any other method would be, however will likely make heavy use of Java's reflections library. This method will access the information provided in an instance of an annotation via the interface defined earlier. This method must be called explicitly.

# Other Links
[SwaggerGen Annotation Usage](https://github.com/AES-Outreach/SwaggerGen/wiki/SwaggerGen-Annotation-Usage)