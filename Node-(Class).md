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
- SetType(string typeName)
- RefreshPanels()
- AddEssentialPanels()
- SetAdditionalInfo(string key, object value)
- GetAdditionalInfo(string key)
- DeleteAdditionalInfo(string key)
- DrawHTMLGrid(Vector2 position, float divScale, Vector2 buttonScale)
- RefreshConButtonsAndPositions(Element container, Vector2 buttonScale)