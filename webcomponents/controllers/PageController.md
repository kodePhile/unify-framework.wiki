The _PageController_ is a web component that receives user action requests originating from a page in the web browser and returns appropriate responses. It is also linked to a session _PageBean_ that serves as the primary value object that backs all the widget instances declared in the UPL page template bound to it. Parameters sent with browser requests are used to populate the _PageBean_ properties of the page controller through binded UPL page elements. Requests are handled by a set of dedicated methods that are named to match the action part of the request URLs. Its within these methods that the _PageController_ is expected to interact with business logic components, populate response data into any of the _PageBean_ properties and then decide on which result mappings to route to.An action handling method accepts no parameters, returns a _String_ object and is annotated with the _@Action_ annotation.

<img src="images/webcomponents/controllers/pagecontroller.png" alt="PageController" align="center">

A web client accesses a page controller action by constructing a correct client request URL string. A combination of the page controller name and the action name (the method name) form the trailing part of the request URL. For instance if we have a request URL “http://10.200.100.10/bankingapp/retail/accounts/openAccount” the system would retrieve a _PageController_  with name “/retail/accounts” and invoke the controller method with name “openAccount”. As noted earlier, the _openAccount()_ method must be marked with the @Action annotation and must have the correct signature.

<img src="images/webcomponents/controllers/urlbreakdown.png" alt="URLBreakdown" width="560" align="center">

## Result Mappings

A _PageController_ is annotated with the _@ResultMappings_ annotation that defines the mapping of the strings returned by the page controller action methods to specific responses. Every _@ResultMapping_ has a unique name and one or more response declarations that determine the nature of data that is sent back to the client. Responses are represented by _PageControllerResponse_ components and they generate the actual response to be sent back to the browser. 

### ForwardResponse

Used for generating a forward to path response that instructs the web client to forward to a new location determined by specified URL. The target URL is resolved from the path or pathBinding attribute of the component.

```java
@ResultMapping(name = "forwardtoapplication",
        response = { "!forwardresponse path:$s{/application/openPage}" }
```

#### Attributes

| Name | Required | Type | Description |
|------|----------|------|-------------|
| path | false | String | Specifies the path to forward to. |
| pathBinding | false | String | Specifies the name of the _PageBean_ property whose value is the path to forward to. Allows dynamic determination of forward path by changing the value of the _PageBean_ property at runtime. |

### HidePopupResponse

Used for generating a hide popup response that instructs the web client to hide the current document’s popup if it is visible.

```java
@ResultMapping(name = "searchdone",
    response = { "!hidepopupresponse" })
```

### HintUserResponse

Used for generating a hint user response that instructs the web client to display a message as a hint to the user. The message is fetched from the request context _USER_HINT_LIST_ attribute which would have been previously set by any of the _RequestContextUtil.hintUser()_ methods . There is no need to add this response to the response element list of your _@ResultMapping_ annotation as the framework implicitly adds one. 

```java
@ResultMapping(name = “hintUser”, response = { "!hintuserresponse" })
```