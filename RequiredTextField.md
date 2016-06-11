**Javascript**

	/*
	Page onInitialize
	*/
	function onInitialize(requestCycle, jdbcTemplate, factory, userModel) {
	  var form = factory.createForm("form");
	  var requiredTextField = factory.createRequiredTextField(form, "requiredTextField", factory.createPropertyModel(userModel,"requiredTextField"), String.class);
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
	    <input type="text" wicket:id="requiredTextField"/>
	  </form>
	</wicket:extend>
	</body>
	</html>