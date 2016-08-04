This type of Defs define research which you can find in game (Research table)
Its not hard to understand this but i take time to write it by your own (you can use my tool in resource folder)

So there is the code for 1 research:

<?xml version="1.0" encoding="utf-8" ?> 
<ResearchProjectDefs>
-------------------↑↑↑ This is "header", only one in document↑↑↑-------------------------------------- 

<ResearchProjectDef> ← You must start with this, It calls Hey yo there is new project!!
<defName>AlienWarfare</defName> ← This define name in code, if you want use this in code for example you need this before you will start other reseach, so name it how you like it but watch out! you cant use spaces!!!
<label>Alien Warfare</label> ← This is name visibly in game, and its translatable, doesnt be same as name above
<description>Firs step to mastery enemy weapon system for your own good"</description> ← Small describe of research project, also translatable
<baseCost>800</baseCost> ← How much points you will need to generate before this technology will be unlocked
<prerequisites> ← This is "command" which tells you will need other reseach before you can do this one
<li>AlienTechnology</li> ← You can have lots of required research, but everone must be in tag <li></li>
</prerequisites>
<techLevel>Alien</techLevel> ← Tech level define if you able to do this research, for advanced players it means you cant do few stuff when you at low tech level (Avalible TechLVL: Neolithic, Medieval, Industrial, Spacer)
<requiredResearchBuilding>AlienResearchBench</requiredResearchBuilding> ← Defeine which research bench you will need
<requiredResearchFacilities> ← This wil define these research facility you will need before start
<li>HeavyMachineryTable</li> ← Every needed facility must be in tag <li></li>
</requiredResearchFacilities>
</ResearchProjectDef> ← This will end research

---------------------------↓↓↓ This will end file
</ResearchProjectDefs>
