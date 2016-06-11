**Javascript**

	/*
	Page onInitialize
	*/
	function onInitialize(requestCycle, jdbcTemplate, factory, userModel) {
	  var form = factory.createForm("form");
	  var numberTextField = factory.createNumberTextField(form, "numberTextField", factory.createPropertyModel(userModel,"numberTextField"), Float.class);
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
	    <input type="text" wicket:id="numberTextField"/>
	  </form>
	</wicket:extend>
	</body>
	</html>