At present we think of a Model primarily as a domain as defined in the Shlaer-Mellor modeling methodology. But there should be no reason why we cannot extend our definitions to accommodate a variety of modeling languages. Great care has been taken to avoid incorporating any Shlaer-Mellor specific terminology in the structure of the Bridge domain. In fact, this is why we use the term 'Model' instead of [domain](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Domain).

From a bridging perspective, a Model is simply a cohesive set of interconnected modeling elements defined by a modeling language for which a metamodel has been defined. We require a metamodel since it defines the components that are bridgeable in any given modeling language.  

### Identifiers
1. Name

### Attributes
#### Name

For Shlaer-Mellor xUML this will be the name of the Domain. Otherwise it corresponds to some packaging concept in whatever modeling methodology defines the Model.

**Type:** Model Name, based on String