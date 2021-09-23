# Top Level
## Plugin Blacklist
  ![](https://i.imgur.com/Eh5YEoD.png)   
  *Type: List<ModKey>*  
  You can add plugins that you don't want the patcher to override here.   
  Always takes priority over all other whitelists/blacklists.  

## Edge Glow Settings (EFSH - Effect Shader)
  ![](https://i.imgur.com/4gjbEYc.png)  
  *Type: class*  
  These are settings related to **EFSH** *(Effect Shader)* records.  
  Effect Shader records control the "glowing skin/edge" effect, and is the primary focus of the patcher.  

### Enable Whitelist
  *Type: bool*  
  This toggles the whitelist.  
  When this is unchecked *(set to false)*, the Effect Shader Whitelist is not checked and all effect shaders not specified in the blacklist are patched.  

### Whitelist
  *Type: List<FormLink<EffectShader>>*  
  If enabled, only effect shaders specified here will be patched.

### Blacklist
  *Type: List<FormLink<EffectShader>>*  
  Effect shaders specified here will not be patched, regardless of whether they appear on the whitelist or not.

### Other Effect Shader Settings
  The other values here correspond with **EFSH** subrecords, and share the same names.

## Visual Effect Settings (ARTO - Art Object)
  ![](https://i.imgur.com/RJ1Tcje.png)  
  *Type: class*  
  These settings are related to **ARTO** *(Art Object)* records.  
  Art Object records

### Model Filepath
  *Type: string*  
  The value specified here overrides this subrecord of **ARTO** *(Art Object)*:  
  ![](https://i.imgur.com/OUfIPQ8.png)

### Enable Whitelist
  *Type: bool*  
  This toggles the whitelist.  
  When this is unchecked *(set to false)*, the Art Object Whitelist is not checked and all effect shaders not specified in the blacklist are patched.  

### Whitelist
  *Type: List<FormLink<ArtObject>>*  
  If enabled, only Art Objects specified here will be patched.

### Blacklist
  Art Objects specified here will not be patched, regardless of whether they appear on the whitelist or not.