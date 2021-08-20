### Constructor
(string name, NodeType type, Vector2 position)
### Properties
- [**string**](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) name
- [**Connection[]**](https://github.com/muratrencber/html-node-editor/wiki/Connection-(Class)) connectionsTo
- [**Connection[]**](https://github.com/muratrencber/html-node-editor/wiki/Connection-(Class)) connectionsFrom
- [**string{}**](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) additionalInfo
- [**Node[]**](https://github.com/muratrencber/html-node-editor/wiki/Node-(Class)) children
- [**bool**](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) isChild
- [**Element**](https://developer.mozilla.org/en-US/docs/Web/API/Element) HTMLGridElement
- [**Element**](https://developer.mozilla.org/en-US/docs/Web/API/Element) HTMLLeftButton
- [**Element**](https://developer.mozilla.org/en-US/docs/Web/API/Element) HTMLRightButton
- [**Element**](https://developer.mozilla.org/en-US/docs/Web/API/Element) HTMLDummyContainer
- [**Vector2**](https://github.com/muratrencber/html-node-editor/wiki/Vector2-(Class)) position
### Functions
- [**SetType**](#settypestring-typename)([**string**](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) typeName)
- [**RefreshPanels**](#refreshpanels)()
- [**AddEssentialPanels**](#addessentialpanels)()
- [**SetAdditionalInfo**](#setadditionalinfostring-key-object-value)([**string**](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) key, [**Object**](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) value)
- [**GetAdditionalInfo**](#getadditionalinfostring-key)([**string**](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) key)
- [**DeleteAdditionalInfo**](#deleteadditionalinfostring-key)([**string**](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) key)
- [**DrawHTMLGrid**](#drawhtmlgridvector2-position-float-divscale-vector2-buttonscale)([**Vector2**](https://github.com/muratrencber/html-node-editor/wiki/Vector2-(Class)) position, [**float**](https://developer.mozilla.org/en-US/docs/Web/CSS/float) divScale, [**Vector2**](https://github.com/muratrencber/html-node-editor/wiki/Vector2-(Class)) buttonScale)
- [**RefreshConButtonsAndPositions**](#refreshconbuttonsandpositionselement-container-vector2-buttonscale)([**Element**](https://developer.mozilla.org/en-US/docs/Web/API/Element) container, [**Vector2**](https://github.com/muratrencber/html-node-editor/wiki/Vector2-(Class)) buttonScale)
### SetType([**string**](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) typeName)
### RefreshPanels()
### AddEssentialPanels()
### SetAdditionalInfo([**string**](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) key, [**Object**](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) value)
### GetAdditionalInfo([**string**](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) key)
### DeleteAdditionalInfo([**string**](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) key)
### DrawHTMLGrid([**Vector2**](https://github.com/muratrencber/html-node-editor/wiki/Vector2-(Class)) position, [**float**](https://developer.mozilla.org/en-US/docs/Web/CSS/float) divScale, [**Vector2**](https://github.com/muratrencber/html-node-editor/wiki/Vector2-(Class)) buttonScale)
### RefreshConButtonsAndPositions([**Element**](https://developer.mozilla.org/en-US/docs/Web/API/Element) container, [**Vector2**](https://github.com/muratrencber/html-node-editor/wiki/Vector2-(Class)) buttonScale)