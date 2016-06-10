**Javascript**

	/*
	Page onInitialize
	*/
	function onInitialize(requestCycle, jdbcTemplate, factory, userModel) {
	  var form = factory.createForm("form");
	  var renderer = factory.createChoiceRenderer("id","text");
	  
	  var optionA = factory.createMap();
	  optionA.put("id","MissA");
	  optionA.put("text","Miss A Description");
	  
	  var optionB = factory.createMap();
	  optionB.put("id","MissB");
	  optionB.put("text","Miss B Description");
	  
	  var choices = factory.createList();
	  choices.add(optionA);
	  choices.add(optionB)
  
	  var checkBoxMultipleChoice = factory.createCheckBoxMultipleChoice(form, "checkBoxMultipleChoice", factory.createPropertyModel(userModel,"checkBoxMultipleChoice"), factory.createListModel(choices), renderer);
	}
	
	/*
	Page onBeforeRender
	*/
	function onBeforeRender(requestCycle, jdbcTemplate, factory, userModel) {
	}

**Markup HTML**

	<!DOCTYPE html>
	<html xmlns:wicket="http://wicket.apache.org">
	<head>
	  <meta charset="utf-8"/>
	</head>
	<body>
	<wicket:extend>
	  <form wicket:id="form">
	    <span wicket:id="checkBoxMultipleChoice"></span>
	  </form>
	</wicket:extend>
	</body>
	</html>