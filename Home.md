# Introduction

This is a guide for developing with the Custom Skills Framework.

### What is Custom Skills Framework?

Custom Skills Framework is a framework for installing new skills for Geralt. Traditionally installing/uninstalling skills was achieved through a byproduct of using ```cleardevelop```. Unfortunately this approach had unintended side-effects like wiping your character's skill point allocations and XP levels. This framework aims to provide your users with the best install/uninstall experience without the consequences and annoyances of ```cleardevelop```. It also aims to significantly streamline the development experience of custom skills by wiring up all the required components for you.

### Who is this guide for?

This guide is intended for developers. It will try and walk you through the steps of creating a custom skill of your own, but the best explanation may still simply be to view the code of my custom skills.



## Process Overview

Though this framework tries to do as much for you as possible, there are still several things you as the developer need to finish on your own.

1. [Bundle geralt_skills.xml with your new skills](https://github.com/cvax/modCustomSkillsFramework/wiki/Development-Process#step-1-geralt_skillsxml)
2. [Create icons for your skills](https://github.com/cvax/modCustomSkillsFramework/wiki/Development-Process#step-2-custom-icons)
3. [Cooking your mod](https://github.com/cvax/modCustomSkillsFramework/wiki/Development-Process#step-3-cooking-with-mod-kit)
4. [Create custom Mod menu .xml to manage the skill](https://github.com/cvax/modCustomSkillsFramework/wiki/Development-Process#step-4-mod-menu-xml)
5. [Hook up the String Definitions](https://github.com/cvax/modCustomSkillsFramework/wiki/Development-Process#step-5-string-definitions)
6. [Create custom key bindings](https://github.com/cvax/modCustomSkillsFramework/wiki/Development-Process#step-6-key-bindings)
7. [Program your skill's behavior logic](https://github.com/cvax/modCustomSkillsFramework/wiki/Development-Process#step-7-program-custom-skill-logic)




## Limitations

This mod is currently intended for Sign skills. I am looking to expand this to support additional categories of skills in the future.