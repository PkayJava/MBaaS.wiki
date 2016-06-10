**Javascript**

	/*
	Page onInitialize
	*/
	function onInitialize(requestCycle, jdbcTemplate, factory, userModel) {
	  var form = factory.createForm("form");
	  var checkBox = factory.createCheckBox(form,"checkBox",factory.createPropertyModel(userModel,"checkBox"));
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
	    <input type="checkbox" wicket:id="checkBox"/>
	  </form>
	</wicket:extend>
	</body>
	</html>