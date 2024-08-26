# Usage guide for the Godot XMLNode

***Warning*** you will be able to create invalid xml. If you use the attribute add method I escape spaces with underlines but not more.
You will be able to have spaces or numbers in tag names. Use your brain please.

There are several ways to create XML nodes:

## In the editor

The XML nodes can be easily added in the editor like other nodes.

Set the Node Type, Node Text and Tag Name fields accordingly.

Node Text is always the text in the node regardless of type:

`<tag>Text</tag>`

or

`<!--text -->`

See "EDITOR NODES -> XML" for the example:

	func _on_btn_editor_node_to_text_button_up() -> void:
		var root:XmlNode = xml_as_nodes.get_child(0);
		var xmlFile:String = root.writeXmlLine()
		xml_loaded.text = xmlFile
		print(xmlFile)

![grafik](https://github.com/user-attachments/assets/bee03fa2-e0a3-4c71-8507-063c0b2ce2bf)


# By Code

Example "BETTER -> XML" create a node with the static methods, then add Attributes and other node there.
The Return values is the new node so its not a fluent interface.

	func _on_btn_more_fancy_create_button_up() -> void:
		var root:XmlNode = XmlNode.newNodeWithText("root", "Text")
		root.addAttributes("Att1", "A")
		root.addAttributes("Att2", "B")
		root.addComment("Test Comment")
		root.addNode("A1")
		root.addNodeWithText("A2", "A2Text")
		root.addNodeClosed("A3")
		root.addNode("A4").addCData("CDATA-HERE-ADDED")
		
		var xmlFile:String = root.writeXmlLine()
		xml_loaded.text = xmlFile
		print(xmlFile)

The unformated result:

	<root Att1="A" Att2="B">Text<!-- Test Comment --><A1></A1><A2>A2Text</A2><A3/><A4><![CDATA[CDATA-HERE-ADDED]]></A4></root>
