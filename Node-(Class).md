### Constructor
(string name, NodeType type, Vector2 position)
### Properties
- string name
- Connection[] connectionsTo
- Connection[] connectionsFrom
- string{} additionalInfo
- Node[] children
- bool isChild
- Element HTMLGridElement
- Element HTMLLeftButton
- Element HTMLRightButton
- Element HTMLDummyContainer
- Vector2 position
### Functions
- SetType(string typeName)
- RefreshPanels()
- AddEssentialPanels()
- SetAdditionalInfo(string key, object value)
- GetAdditionalInfo(string key)
- DeleteAdditionalInfo(string key)
- DrawHTMLGrid(Vector2 position, float divScale, Vector2 buttonScale)
- RefreshConButtonsAndPositions(Element container, Vector2 buttonScale)