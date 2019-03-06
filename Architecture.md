# SwaggerGen Annotations
We have created a custom set of Java annotations and using Reflection within Java, we can read through a project importing these to generate Swagger documentation. 

## Data
This solution accomplishes it's functionality through a series of parsers and translators, that read data from the input space (annotations, JSON schemas, and config files) and maps that same information to the output space (a Swagger file). The different formats that the data take along the way are described here:

![Format Translations img](http://www.plantuml.com/plantuml/png/ZP71IiGm48RlUOgyG5z0be2u21OqY_4c7iPcJ8FToPBCua5yTtCmx7HRgCUXNx_C_yy9Xay8g1_eT6PN9zIxtJCE31GcD4P_AwqRT4kK61Zz8_AO_8Aiw8yIVE_ianj6FC8cUfVe8uRxE655zy3m3cL6IbdtEaRlaTuwyP_IOX38zTQgscQfz-a8aTPYI-fWUxkQGlhicJU40lktSVimxWj2mFnNtxhn-dYTcQrxqtgAYVG1Si6iPEMcrY3WlhvS4gbBDzr2-9A1oWISif8V6jboNMI_)


## Domain
The domain describes the Java objects that provide no functionality, but act as containers for the data being acted upon by the rest of the system.

### Input
Items in the input domain are Java objects constructed to match the structure of the data coming in.

A JSON Schema is a JSON file the describes the format of other JSON files. The JsonSchema is a Java representation of that JSON file.

![SchemaIn img](http://www.plantuml.com/plantuml/png/dP3D2i8m48JFzYcM7iKUF2jz044Gwar4Gbqqs9-Gx2M8x-wMfKd0YE2fEpFVbjcqdN8ETcuSclQElO9d0U1aRCZguSPQN-TvGTuW7Eneq98_ik1OCY1D7MvOxvNPYhSAQ0r69esEcU239kpPUHM5LE7bYom7PAhqG0zYdyuHJf2q9KYNA8qYGZj48tF6lxMJjolN9LHLFNqpTtmZGpuFl_wJvKBwkH2vPSAz0G00)

### Output
Items in the output domain are Java objects constructed to match the structure of the data going out.

The Path object stores all of the data that Swagger uses to describe a path. It is structured to use the same format as a Swagger file so that it can be easily written to a YAML or JSON Swagger file.

![Path img](http://www.plantuml.com/plantuml/png/ZL6zJiGm3Dxz55P7f0wi7HWEWHX0GXml42M6HchYNE8E5UgxSwH9QSMFRhBxrT_Ff-X1fOJFIdhy0CGMmtdjy2ZH-dUO0PQ3Esy2Mo_bA8tEgJZLkumPIZhQ89Rzbf-bc-i6s_O6cwjcbUhmGIGyaVHi06gEg1m9nUBZbQF_JGe-iEuMzYDhzVKxmv5EeuraEZmm3wGyp3khe-x9gM8cKw0YydfUC_R6qIafw7t-oALgpjeipuqar9QxwYkjXdYXqqX93cocNOXRza9UrXWfYwvuyPZXXqsU6zLlenJO9oekcWrTydYLzgVyhpKh2pu1)

The Content object represents the contents of a body of a request. This in the output domain equivalent of the JsonSchema object.

![Content img]()

## Solution Structure
The package diagram below describes the intended purpose of each component. Data flows from input to output with each of the various components acting when appropriate.

![package diagram img](http://www.plantuml.com/plantuml/png/XP51ReGm34NtEOLFm04YnB9IkncfDx12ogG51oMcLJNgtHjWBASmKbU8__wtlvmPtGSE7fvfNXZQzjKxHXf6ttLmC-R7676yb6-EL3nF2QSplopytmWaYemS8Xr07oSCcmWWMjpdtOgauenytMq09LyZ5uaziTBDeJpGUTnxZfJTrK_uDrPLUqF7CNqV2W-UVC823Zedf3m-09yuXhxITK3JoGuBI_RPoCQcaFq85bpoo8Lfh6sQwfuMYg7FHjUiNDttqOgRRdzoAyqAtOGrA6zjOSQqvkx_MoMzcTOAagmE89NYmcUeKS6wLOAN1-GhXJNq2m00)