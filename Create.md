# Create

Entities, Collections, and Attributes can be created from the "Create" portal, accessible via the button on the navigation menu.

![Create Portal](img/create_portal.png)

For each option, the required details are highlighted in red, and all optional fields are highlighted in green.

## Creating Entities

**Name (Required)**: A name must be specified for each Entity. The names do not have to be unique, however unique names are strongly encouraged. There are no character restrictions for names.

**Owner (Required)**: Entities must be assigned an owner. This can be either the current user, or another user.

**Created (Required)**: A date and time should be assigned marking when the Entity came into existence. This can be when it is inputted into MARS, or in the case of a physical Entity, when it was derived or created physcially.

**Description** (Optional): A description can be provided to give context to the name of the Entity. The description should not be a replacement for metadata which can be specified later on.

**Origins** (Optional): An Origin Entity is an Entity that was used to create the current Entity. Relationally, this is the equivalent of a "parent". Origins can only be specified using Entities already existing in MARS. Multiple Origins can be assigned to one Entity.

**Products** (Optional): A Product Entity is an Entity that has been derived from the current Entity. Relationally, this is equivalent to a "child". Products can only be specified using Entities already existing in MARS. Multiple Products can be assigned to one Entity.

**Attributes** (Optional): Attributes can be created and assigned to Entities. Either a template Attribute can be utilized, or a new Attribute can be created specifically for that Entity. Attributes are explained in detail in [Concepts](Concepts.md) and on this page under [Creating Attributes](#creating-attributes).

## Creating Collections

**Name (Required)**: A name must be specified for each Collection. The names do not have to be unique, however unique names are strongly encouraged. There are no character restrictions for names.

**Owner (Required)**: A Collection must be assigned an owner. This can be either the current user, or another user.

**Description (Required)**: A description of the Collection.

## Creating Attributes

**Name (Required)**: A name must be specified for each Attribute. The names do not have to be unique, however unique names are strongly encouraged. There are no character restrictions for names.

**Description (Required)**: A description of the Attribute.

**Values (Required)**: A set of values assigned to the Attribute. Values must be named, however they are not required to have data associated with them. In some cases, it may be useful to have pre-filled data assigned to a value.

| Value  | Data Type                                      |
| ------ | ---------------------------------------------- |
| Date   | Input a date and time                          |
| Text   | Input a short length of text                   |
| Number | Input an integer                               |
| URL    | Any form of URL                                |
| Entity | Select another Entity                          |
| Select | Create a set of options for a drop-down select |
