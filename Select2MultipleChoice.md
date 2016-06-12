**Javascript**

	/*
	Page onInitialize
	*/
	function onInitialize(requestCycle, disk, jdbcTemplate, factory, userModel) {
	  var form = factory.createForm("form");
	  var renderer = factory.createChoiceRenderer(Jdbc.Menu.MENU_ID,Jdbc.Menu.TITLE);
	  var select2 = factory.createSelect2MultipleChoice(form, "select2", renderer)
	}
	
	function select2__query(jdbcTemplate, factory, term, page) {
	  var items = jdbcTemplate.queryForList('select * from ' + Jdbc.MENU);
	  var options = new ArrayList();
	  for each (item in items) {
	    var option = factory.createOption(item.get(Jdbc.Menu.MENU_ID),item.get(Jdbc.Menu.TITLE));
	    options.add(option); 
	  }
	  return options;
	}
	
	function select2__has_more(jdbcTemplate, term, page){
	  return false;
	}

	function select2__to_choices(jdbcTemplate, ids) {
	  return jdbcTemplate.queryForList("select * from " + Jdbc.MENU + " WHERE " + Jdbc.Menu.MENU_ID + " in (?)",ids);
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
	    <select wicket:id="select2" style="width:100%"></select>
	  </form>
	</wicket:extend>
	</body>
	</html>