# Plugin Blacklist
  ![](https://i.imgur.com/Eh5YEoD.png)   
  *Type: List<ModKey>*  
  You can add plugins that you don't want the patcher to override here.   
  Always takes priority over all other whitelists/blacklists.  

# Edge Glow Settings (EFSH - Effect Shader)
  *Type: class*  
  These are settings related to **EFSH** *(Effect Shader)* records.  
  Effect Shader records control the "glowing skin/edge" effect, and is the primary focus of the patcher.  

## Enable Whitelist
  ![](https://i.imgur.com/h4E6519.png)  
  *Type: bool*  
  This toggles the whitelist.  
  When this is unchecked *(set to false)*, the Effect Shader Whitelist is not checked and all effect shaders not specified in the blacklist are patched.  

## Whitelist  
  ![](https://i.imgur.com/arjFjHI.png)  
  *Type: List<FormLink<EffectShader>>*  
  If enabled, only effect shaders specified here will be patched.

## Blacklist
  ![](https://i.imgur.com/097nU0K.png)  
  *Type: List<FormLink<EffectShader>>*  
  Effect shaders specified here will not be patched, regardless of whether they appear on the whitelist or not.

## Common Names
  *Type: List<string>*  
  The common names list acts like an extension to the whitelist, and like the *Whitelist*, only functions when *Enable Whitelist* is checked/true.  
  All Editor IDs are checked to see if they contain any Common Names, and if they do, that record is considered to be whitelisted and will be patched so long as it does not appear on the blacklist.

## Other Effect Shader Settings
  The other values here correspond with **EFSH** subrecords, and share the same names.

# Visual Effect Settings (ARTO - Art Object)
  ![](https://i.imgur.com/RJ1Tcje.png)  
  *Type: class*  
  These settings are related to **ARTO** *(Art Object)* records.  
  Art Object records

## Model Filepath
  ![](https://i.imgur.com/8XHAPOZ.png)  
  *Type: string*  
  The value specified here overrides this subrecord of **ARTO** *(Art Object)*:  
  ![](https://i.imgur.com/OUfIPQ8.png)

## Enable Whitelist
  ![](https://i.imgur.com/h4E6519.png)  
  *Type: bool*  
  This toggles the whitelist.  
  When this is unchecked *(set to false)*, the Art Object Whitelist is not checked and all effect shaders not specified in the blacklist are patched.  

## Whitelist
  ![](https://i.imgur.com/p8cOyUT.png)  
  *Type: List<FormLink<ArtObject>>*  
  If enabled, only Art Objects specified here will be patched.

## Blacklist
  ![](https://i.imgur.com/097nU0K.png)  
  Art Objects specified here will not be patched, regardless of whether they appear on the whitelist or not.

## Common Names
  *Type: List<string>*  
  The common names list acts like an extension to the whitelist, and like the *Whitelist*, only functions when *Enable Whitelist* is checked/true.  
  All Editor IDs are checked to see if they contain any Common Names, and if they do, that record is considered to be whitelisted and will be patched so long as it does not appear on the blacklist.