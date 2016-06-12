**Javascript**

	/*
	Page onInitialize
	*/
	function onInitialize(requestCycle, disk, jdbcTemplate, factory, userModel) {
	  var form = factory.createForm("form");
	  var file = factory.createMultiFileUpload(form,"file");
	  var image = factory.createImage(form,"image");
	  var okay = factory.createButton(form,"okay");
	}

	function okay__on_submit(requestCycle, disk, jdbcTemplate, button, userModel) {
	}

	/*
	Page onBeforeRender
	*/
	function onBeforeRender(requestCycle, disk, jdbcTemplate, factory, userModel) {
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
	    <input type="file" wicket:id="file"/>
	    <button type="submit" wicket:id="okay">Okay</button>
	  </form>
	</wicket:extend>
	</body>
	</html>