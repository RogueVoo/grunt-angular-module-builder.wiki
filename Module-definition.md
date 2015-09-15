This plugin use non standard module definition scheme. For build module you must handle definition rule written in this page.

The module source files must be splited and placed in directory. [The components of module](https://docs.angularjs.org/api/ng/type/angular.Module) must be placed as text files with `.js` extension in subdirectories named type of component. The name of component will be match file name without extension.

##Example module source directory tree##
	exampleModule/  <-- Module directory
		constant/   <-- Constants directory
			*.js    <-- Constants source files
		value/      <-- Values directory
			*.js    <-- Values source files
		provider/   <-- Providers directory
			*.js    <-- Providers source files
		factory/    <-- Factories directory
			*.js    <-- Factories source files
		service/    <-- Services directory
			*.js    <-- Services source files
		decorator/  <-- Decorators directory
			*.js    <-- Decorators source files
		animation/  <-- Animations directory
			*.js    <-- Animations source files
		controller/ <-- Controllers directory
			*.js    <-- Controllers source files
		directive/  <-- Directives directory
			*.js    <-- Directives source files
		filter/     <-- Filters directory
			*.js    <-- Filters source files
		module.js   <-- Mudule defendion source file
		config.js   <-- Mudule configuration function source file
		run.js      <-- Mudule run function source file
