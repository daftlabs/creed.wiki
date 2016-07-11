The following text editors are approved for Daft Lab project use, but this is not an exhaustive list. If you want to use a different one, and can you can prove it's merit, then go for it.

## VIM
All developers should know the basics of using VIM, as it is the standard text editing environment on Linux based servers. It's also automatically available on OSX systems.

Pros:
* Ubiquitous
* Unmatched text editing speed due to modal based editing
* Plugins can fill in the gaps in functionality
* Free

Cons:
* Awful default configuration
* Lacks advanced refactoring and debugging features of IDEs

## Sublime Text
Pros:
* Sane default configuration
* Plugins can fill in the gaps in functionality
* Easy to pick up

Cons:
* Lacks advanced refactoring and debugging features of IDEs

Notes:
* You can configure Sublime Text 2 to highlight Lavender like Jade by entering these commands:

cd ~/Library/Application\ Support/Sublime\ Text\ 2/Packages
git clone https://github.com/davidrios/jade-tmbundle Jade

Then, in Sublime, open the file you want to work with and select View > Syntax > jade-tm bundle > Jade

## Atom

Atom is github's open source alternative to Sublime. It is very similar, but somewhat cleaner. The entire app is written in a web view, so plugins/extensions can be written in Javascipt.

## PHP Storm
Pros:
* Advanced meta information and insight into large codebase
* Refactoring and interactive debugging tools built in

Cons:
* PHPStorm doesn't have ​_cons_​. It is perfect, published fully-formed and idealized from JetBrains like Athena birthed from the head of Zeus.

Tips:
* http://stackoverflow.com/questions/12496669/code-reformatting-on-save-in-phpstorm
