If you want to minimize interface of Tampermonkey and maximize useful space of the editor window this wiki could be helpful.  
##### How it looks:  
<table><tr><td align='center'>

###### Tampermonkey settings before and after 
<a href='https://github.com/almaceleste/userscripts/raw/master/img/tm_settings_advanced_before.png' title='before'><img src='https://github.com/almaceleste/userscripts/raw/master/img/tm_settings_advanced_before.png' alt='before' width='50%'/></a><a href='https://github.com/almaceleste/userscripts/raw/master/img/tm_settings_advanced_after.png' title='after'><img src='https://github.com/almaceleste/userscripts/raw/master/img/tm_settings_advanced_after.png' alt='after' width='50%'/></a>
</td><td align='center'>

###### Tampermonkey editor before and after 
<a href='https://github.com/almaceleste/userscripts/raw/master/img/tm_editor_before.png' title='before'><img src='https://github.com/almaceleste/userscripts/raw/master/img/tm_editor_before.png' alt='before' width='50%'/></a><a href='https://github.com/almaceleste/userscripts/raw/master/img/tm_editor_after.png' title='after'><img src='https://github.com/almaceleste/userscripts/raw/master/img/tm_editor_after.png' alt='after' width='50%'/></a>
</td></tr></table>

##### You could do it in several following steps:  
  1. Open `Tampermonkey` extension options  
  2. Click `Settings` tab  
  3. Change `Config mode` from `Notice`  
    <img src='https://github.com/almaceleste/userscripts/raw/master/img/tm_settings_notice.png'/>  
   to `Advanced`  
    <img src='https://github.com/almaceleste/userscripts/raw/master/img/tm_settings_advanced.png'/>  
  4. Paste `css` rules from the [tampermonkey.css](https://github.com/almaceleste/userscripts/raw/master/css/tampermonkey.css) file (or your own rules) to the `User CSS` textbox  
    <img src='https://github.com/almaceleste/userscripts/raw/master/img/tm_settings_code.png'/>  
    4.1. if you use `dark` theme (layout) you could add at the end this rule:  
      ```
      .dark .tr_tabs_alt {
          background-color: unset !important;
      }
      ```
  5. Click `Save` button and then `Ok` button on the warning message  
    <img src='https://github.com/almaceleste/userscripts/raw/master/img/tm_settings_confirm.png'/>  

Enjoy