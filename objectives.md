# Objectives of Reveries-authoring-client
## Functional objectives

Reveries authoring client was created in the context of [ReVeRIES Project](http://reveries-project.fr). The functional objective of the application is to allow non CS experts to design **Mobile Learning Serious Games**. 

To formalize this objective, we created a high-level model of *MLSG* (TODO put reference to metamodel). This metamodel was designed to ensure the expressivity needed in different *MLSG* scenarios. 
Practically, the metamodel was constructed after an initial experiment involving botanical sciences experts together with Learning Games experts to create an initial set of scenarios. (TODO put ref to paper)

Reveries authoring client can therefore be seen as a generator of scenarios conform with this metamodel. Practically, it means that a scenario conform to the metamodel can be expressed in Reveries authoring client. This can be checked using the JSON representation of a *MLSG* [see backend implementation for details](https://github.com/gick/reveries-stable-servers/wiki/tech)

## Technical choices

TODO complete

1. Web application
2. (Custom element)[https://www.w3.org/TR/custom-elements/]-> Reusability of building blocks 
3. Polymer Web application -> Currently SOA implementation 