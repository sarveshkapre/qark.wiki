# Creating a plugin for QARK


Creating a plugin in QARK is easy if you follow the steps explained below. Yapsy plugin system is used to manage plugins.

Each plugin has two components
	1. Python file;"example.py" file - containing the code for plugin
	2. Text file with same name as plugin followed by .yapsy-plugin extension; "example.yapsy-plugin"

You can enable or disable any plugin. To disable the plugin, the text file extension must be followed by - ".disabled". Example syntax -> "example.yapsy-plugin.disabled"

# Example of plugin structure

Given below is a example code for plugins. You can refer -> qark/qark/plugins/ -> for more examples.
The code given below can traverse down the AST using PLYJ (Python Lex Yacc) parser and recursively search for function name. 
If you need to write a plugin to find any vulnerable function, just replace the <function-name> tag and <regex> tag with the required string.
You can also scan the entire file with a simple regex but this is considered as lo-fi(low fidelity). However under certain circumstances like finding hardcoded API key or password, this can be a very useful and reliable approach.

# Example Plugin

`import sys, os, re`
`sys.path.insert(0, os.path.dirname(os.path.realpath(__file__)) + '../lib')`
`from yapsy.IPlugin import IPlugin`
`from plugins import PluginUtil`
`from modules import common`
`from lib.pubsub import pub`
`import lib.plyj.parser as plyj`
`import lib.plyj.model as m`

`#Replace the <**class name**> below with any self explainatory name you wish for your plugin.`
`class <**class name**>(IPlugin):`
	`# If you are searching for example function -> EXAMPLE_REGEX = r'example'`
    `<REGEX_NAME> = r'<**name of the string you need to search enclosed in quotes**>'`

    `def __init__(self):`
    	`# self.name will reflect the name to be displayed on the progressbar. This can be like "Hardcoded API keys plugin"`
        `self.name = '<name to be displayed on the progressbar>'`

    `#recursive function to check for the function name by traversing down the AST constructed by parser PLYJ`

    `def recursive_function_call(self, t, filename, res):`

        `if type(t) is m.MethodDeclaration:`
        	`# Replace this <**REGEX_NAME**> with EXAMPLE_REGEX declared above.`
            `if str(t.name) == self.<**REGEX_NAME**>:`
            	`# "PluginUtil.reportInfo" can be replaced by "PluginUtil.reportWarning" or "PluginUtil.reportVulnerability" `
            	`# Depends on the type of warning/info/vulnerability you want to display`
                `PluginUtil.reportInfo(fileName, self.DISPLAY_ON_TERMINAL(fileName), res)`
        `elif type(t) is list:`
            `for x in t:`
                `self.recursive_function_call(x, filename, res)`
        `elif hasattr(t, '_fields'):`
            `for f in t._fields:`
                `self.recursive_function_call(getattr(t, f), filename, res)`
        `return`

    `def target(self, queue):`

    	`# Give the list of all files extracted by decompilers`
        `files = common.java_files`
        `global parser, tree, fileName`
        `parser = plyj.Parser()`
        `tree = ''`
        `global res`
        `res = []`

        `count = 0`
        `# Loop through each file`
        `for f in files:`
            `count += 1`
            `pub.sendMessage('progress', bar=self.name, percent=round(count * 100 / len(files)))`

            `# This will contain the path where the file is stored`
            `fileName = str(f)`
            `try:`
                `tree = parser.parse_file(f)`
            `except Exception:`
                `continue`
            `try:`
                `for type_decl in tree.type_declarations:`
                    `if type(type_decl) is m.ClassDeclaration:`
                        `for t in type_decl.body:`
                            `try:`
                                `self.recursive_function_call(t, f, res)`

                            `except Exception as e:`
                                `common.logger.error("Unable to run test plugin " + str(e))`
            `except Exception:`
                `continue`
        `queue.put(res)`

    `def DISPLAY_ON_TERMINAL(self, fileName):`
        `return 'This is the warning message\n' \`
               `'This is the description of the warning message.\n' \`
               `'Filepath: %s\n' \`
               `% fileName`

    `def getName(self):`
        `return "Insecure functions"`

    `def getCategory(self):`
        `# Currently unused, but will be used later for clubbing issues from a specific plugin (when multiple plugins run at the same time)`
        `return "PLUGIN ISSUES"`

    `def getTarget(self):`
        `return self.target`


# Editing text file yapsy.plugin

`[Core]`
`Name = ....`
`Module = name of the python file`

`[Documentation]`
`Author = .....`
`Version = 0.1`
`Website = https://github.com/linkedin/qark/`
`Description = .....`

# Writing Unit test for a plugin in QARK

This is the simplest part. You can add as many unit test cases as you want. This is just a sample example python file to write unit tests. This can be more comprehensive as per requirement.

`from plugins import PluginUtil`
`from plugins.<Name of the python file without .py extension> import <Class Name in the python file>`

`plugin = <Class Name in the python file>()`

`def test_regex():`
	`text = <write any string you want to test>`
    `assert PluginUtil.contains(plugin.<REGEX NAME>, text) is True/False #depends on your match`

`if __name__ == '__main__':`
    `test_regex()`