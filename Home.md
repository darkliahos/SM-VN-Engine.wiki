# Introduction

This is a Visual novel engine which is not sure what it wants to be, it handles dialogue, jumping between scenarios and choices the character needs to make. Its not quite feature complete but we hopefully can aim to be there. 

# Language Specs

Currently we are using the 0.0.7 version of the language spec, this will be main standard for Milestone 1 release, when we get ready for Milestone 2, we will uptick the minor version by 1, so will start at 0.1.0.  

The dirty parser fully implements all the commands for this version and as such any breaking changes from now will result in a new parser to be created to maintain backward compatibility. Any new features that do not break anything in the standard will be added.

# Coding standards

There is not many out there at the moment,

Some ideas are: 

- All state changes or reads must go through the state manager. 
- Unless the its a purely aesthetic change, PRs should have some unit tests especially if its the parsers.
- AI generated code is allowed however must be submitted by human and clearly explained.
- Low quality PRs without description or explanation will be asked to elaborate, if there is no effort to improve the PR they will be closed after 30 days. 

 
# The Future

Depending on how the first milestone goes, I have a few ideas on what direction I want this engine to go however I am open to suggestions and if people want to contribute they are more than welcome to. I am not precious about the vision of where this goes, also this engine is fully open source, so grab the code create games publish them, if you want to push some cool changes it will be appreciated. 

* [Feature Roadmap](https://github.com/darkliahos/SM-VN-Engine/wiki/Feature-Roadmap)
* [Debated features](https://github.com/darkliahos/SM-VN-Engine/wiki/Debated-features)