A _Button_ is a user interface component that is clicked to initiate some action. It is a data-holder control with the ability to keep a single value that is transfered to the server during a click event. A button is typically rendered as a rectangle surrounding a text.

Listing 1: Button

```upl
!ui-button:startBtn caption:$s{Start}
```

<img src="images/webcomponents/controls/button1.png" alt="Button" align="center">


Listing 2: Button with icon

```upl
!ui-button:startBtn caption:$s{Start}
    imageSrc:$s{web/images/start.png}
```

<img src="images/webcomponents/controls/button2.png" alt="Button with Icon" align="center">


## Attributes

| Name | Required | Type | Description |
|------|----------|------|-------------|
| imageSrc | true | String | A _String_ value that specifies the image resource to be used when rendering button. This attribute is optional. |
