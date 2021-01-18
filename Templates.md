Welcome to the MCC wiki!

Described on this page is the structure of the template file

## JSON Files Overview
Templates are described in JSON(**J**ava**S**cript **O**bject **N**otation) files, a lightweight data-interchange format. It is easy for humans to read and write. It is easy for machines to parse and generate.  
To Learn more about JSON visit [json.org](https://www.json.org/)

### Base
Every JSON file contains one object with many properties of that object separated with commas.  
An Object is described using Curly Braces `{}`.  
An Array is described using Square Brackets `[]`.  
A String is described by using Quotation Marks `""`.  
An Number is described on its own `42` without any quotations.  
A Boolean is written as either `true` or `false` without any quotations.   
Example  
```json
{
    "stringProperty": "value",
    "numberProperty": 42,
    "objectProperty": {
        "propertyInObject": "string"
    },
    "arrayProperty": [
        "string1",
        "string2"
    ]
}
```

## Template Object Structure
| Property name | Type | Description |
|:---:|:---:|:---:|
| name | <kbd>string</kbd> | A  short description used to identify the template. |
| author | <kbd>string</kbd> | Your name, used to identify the template. |
| previewImage | <kbd>string</kbd> | A URL pointing to an image displaying a preview of the template. |
| width | <kbd>number</kbd> | The width of the output image in pixels. |
| height | <kbd>number</kbd> | The height of the output image in pixels. |
| dpi | <kbd>number</kbd> | The desired DPI of the output image. This doesnt actually affect the quality of the image, only what size it prints on paper. |
| customFonts | <kbd>array</kbd><kbd>Object</kbd> | An array of objects describing custom font files to load. |
| inputs | <kbd>array</kbd><kbd>Object</kbd> | An array of objects describing user inputs. Inputs will be generated in the order they are in this array. |
| layers | <kbd>array</kbd><kbd>Object</kbd> | An array of objects describing layers to be drawn on the image. Layers will be drawn in the reverse order they are in this array i.e., The first layer is drawn last (to be the topmost layer) |

### customFonts
The objects described in the customFonts array must have the following properties.
| Property name | Type | Description |
|:---:|:---:|:---:|
| family | <kbd>string</kbd> | The font family. i.e., Its Name |
| url | <kbd>string</kbd> | The URL that points to the font file. |

You can also include optionally any descriptor specified by the [FontFace Constructor](https://developer.mozilla.org/en-US/docs/Web/API/FontFace/FontFace) e.g., <kbd>weight</kbd>, <kbd>style</kbd>, etc.

### inputs
The objects described in the inputs array are described with the following properties.
| Property name | Type | Description |
|:---:|:---:|:---:|
| name | <kbd>string</kbd> | The name of the field, used in the backend and to link an input to a layer property. |
| type | <kbd>string</kbd> | The type of input field. Possible values are <kbd>text</kbd>, <kbd>file</kbd>, <kbd>combo</kbd>, <kbd>textarea</kbd>, <kbd>checkbox</kbd>. |
| description | <kbd>string</kbd> | Text that is used to label the input. This is displayed to users. |
| default | <kbd>variable</kbd> | **Optional.** The default value that is assigned to the input when it is generated. |
| help | <kbd>string</kbd> | **Optional.** Help text that is displayed just under the input to guide the user one what to put in the field. |
| halfSize | <kbd>boolean</kbd> | **Optional.** Whether the input is half sized. Two half sized inputs after each other will be put onto the same row. |
| options | <kbd>array</kbd><kbd>string</kbd> | **Only for combo type.** An array of string representing the options available in a Combo Box. |

### layers
The objects described in the layers array are described with the following properties.
#### Common
| Property name | Type | Description |
|:---:|:---:|:---:|
| type | <kbd>string</kbd> | The layer type described. Possible values are <kbd>text</kbd>, <kbd>image</kbd>. |
| description | <kbd>string</kbd> | A short description of what the layer is. |
| originX | <kbd>number</kbd> | The distance from the left side of the master canvas the layer will be drawn in pixels. |
| originY | <kbd>number</kbd> | The distance from the top side of the master canvas the layer will be drawn in pixels. |
| width | <kbd>number</kbd> | The width of the layer in pixels. |
| height | <kbd>number</kbd> | The height of the layer in pixels. |
| conditions | <kbd>object</kbd> | **Optional.** An object describing conditions that must be met for the layer to be drawn. This uses a similar notation to MongoDB Queries. |
| inputs | <kbd>object</kbd> | **Optional.** An object describing a mapping between inputs and layer properties. The property key is the property to be mapped to and the value is a string representing the name of the input to be mapped from. |

#### Group Layers
Group layers additionally have the following properties.
| Property name | Type | Description |
|:---:|:---:|:---:|
| layers | <kbd>array</kbd><kbd>object</kbd> | An Array of layer objects (any type including group layers) to be drawn together on a seperate canvas before being drawn to the main canvas. This allows you to perform masking on only certain layers. |

#### Text Layers
Text layers additionally have the following properties.
| Property name | Type | Description |
|:---:|:---:|:---:|
| text | <kbd>string</kbd> | The text to be written on the layer. Typically this is empty and is instead mapped from an input. |
| font | <kbd>string</kbd> | The default font the text will be written in. Uses [CSS Font Formatting](https://developer.mozilla.org/en-US/docs/Web/CSS/font).  |
| fillStyle | <kbd>string</kbd> | The fill style of the text layer. A string representing the color of the text. [See More.](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/fillStyle)  |
| align | <kbd>string</kbd> | The horizontal alignment of the text. Possible Values are <kbd>start</kbd>, <kbd>center</kbd>, <kbd>right</kbd>. |
| baseline | <kbd>string</kbd> | The vertical alignment of the text. Possible Values are <kbd>top</kbd>, <kbd>middle</kbd>, <kbd>bottom</kbd>. |
| wrapText | <kbd>boolean</kbd> | Whether the text should wrap across multiple lines. |
| scaleText | <kbd>boolean</kbd> | Whether the text should reduce the font size automatically to fit on the layer. |
| lineSpacing | <kbd>number</kbd> | The Line Spacing of the text. One lines height is equal to the font size multiplied by this number. 1.4 (140%) is a standard line spacing. |
| textReplace | <kbd>object</kbd> | An object representing text to be replaced. The property key is the search string which will be replaced and the value is the string that will replace it. |
| fontReplace | <kbd>object</kbd> | An object representing alternative fonts to use in the text. The property key is the seperators used to split the text. Using opening and closing brackets are a good choice `()` `{}` `[]` `<>`. The value is an object containing a "font" property and a "fillStyle" property that will be used for the text between the seperators. |

##### fontReplace
The fontReplace object has the following properties.
| Property name | Type | Description |
|:---:|:---:|:---:|
| font | <kbd>string</kbd> | The font the enclosed text will be written in. Uses [CSS Font Formatting](https://developer.mozilla.org/en-US/docs/Web/CSS/font).  |
| fillStyle | <kbd>string</kbd> | The fill style of the enclosed text. A string representing the color of the text. [See More.](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/fillStyle)  |

#### Image Layers
Image layers additionally have the following properties.
| Property name | Type | Description |
|:---:|:---:|:---:|
| url | <kbd>string</kbd> | The URL to the image put on the layer. |
| scale | <kbd>string</kbd> | The type of scaling to apply to the image if it does not match the layer size. Possible Values are <kbd>fill</kbd>, <kbd>fit</kbd>, <kbd>stretch</kbd>. |

#### Mask Layers
Mask layers are similar to Image Layers and additionally have the following properties.
| Property name | Type | Description |
|:---:|:---:|:---:|
| url | <kbd>string</kbd> | The URL to the image put on the layer. |
| scale | <kbd>string</kbd> | The type of scaling to apply to the image if it does not match the layer size. Possible Values are <kbd>fill</kbd>, <kbd>fit</kbd>, <kbd>stretch</kbd>. |
| operations | <kbd>array</kbd><kbd>string</kbd> | An array of strings indicating Composite Operations to perform using the mask image. [See Options](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/globalCompositeOperation) |

#### Fill Layers
Fill layers additionally have the following properties.
| Property name | Type | Description |
|:---:|:---:|:---:|
| fillStyle | <kbd>string</kbd> | The fill style of the fill layer. A string representing the color that will fill the entire layer. [See More.](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/fillStyle) |