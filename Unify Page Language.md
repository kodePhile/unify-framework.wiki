## Overview

Unify Page Language (UPL), a feature of the Unify framework, is a language used for declaring a group of components and specifying the relationship between them. The basic unit of the language is a UPL descriptor which is used to declare a single component and its attribute values. Multiple of these units can be grouped together to define more complex components.

<img src="images/descriptor.png" alt="Descriptor" width="560" align="center">

A descriptor is a string that begins with the exclamation symbol ‘!’ followed by a component type with optional instance ID (depending on component type) and a set of UPL attribute-value pairs. The component type and ID pair is separated by the ‘:’ symbol. An attribute and value pair is also separated by the same symbol. All pairs are separated by any whitespace symbol. An attribute can have different types of values some of which are specified by special tokens. Special tokens begin with the ‘$’ symbol followed by a reserved character, an opening brace, content string and finally a closing brace.

## UPL Component

A UPL component is a specialized _UnifyComponent_ that can be declared with a UPL descriptor. UPL components must implement the _UplComponent_ interface  and can have a set of one or more attributes, called UPL attributes, that determine the nature of the component. UPL attributes are defined using the _@UplAttributes_ and _@UplAttribute_ annotations.

Generally, UPL components are non-singletons and each instance composition is based on a specific locale. A UPL component instance can be obtained directly from the _UnifyContainer_ instance or indirectly using the _UnifyComponentContext_ object. Both objects have the _getUplComponent()_ method that allows us to pass the UPL component descriptor of the component we are interested in and its locale. We also set whether the returned instance should be cached for reuse or not.

## UPL Document

A UPL document is a set of one or more UPL descriptors grouped to define a page. A descriptor can span more than one line in a UPL document. Comments can also be included. A comment begins with double ‘/’ symbol and spans a single line only.

