Welcome to the kankani wiki!

This application is to check the Mule best practices are implemented in your project. This plugin can be installed from the update site to your Anypoint Studio > 7.5.

Rules should be written in the form of groovy files. if you like to add a new rule then add groovy in the below location. 
1. Add groovy files into **\src\main\resources**
2. Add a method which starts with "Validate*" Ex: def String validateUnexportedValues(def arg1) {
3. Your method should return a error type json string

**Sample Implementation**
def String validateIsGlobalExists(def arg1) {
	List<error> errors=[]
	def dir = new File(arg1 + "/src/main/mule")
	list= dir.list
	if(list.contains("global.xml")) {
		return ""
	}else {
		errors.add([foldername:arg1, fileName:"global.xml",lineNumber:"",errorDetails: "global.xml not found", priority: "Critical"])
		return new JsonBuilder(errors).toPrettyString();
	}
	
} 