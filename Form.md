**Javascript**

	/*
	Page onInitialize
	*/
	function onInitialize(requestCycle, jdbcTemplate, factory, userModel) {
	  var form = factory.createForm("form");
	}
	
	/*
	Page onBeforeRender
	*/
	function onBeforeRender(requestCycle, jdbcTemplate, factory, userModel) {
	}

**HTML Markup**

	<!DOCTYPE html>
	<html xmlns:wicket="http://wicket.apache.org">
	<head>
	  <meta charset="utf-8"/>
	</head>
	<body>
	<wicket:extend>
	  <form wicket:id="form"></form>
	</wicket:extend>
	</body>
	</html>