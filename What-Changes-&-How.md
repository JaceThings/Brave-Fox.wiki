## Makes Tab Spacing Better After Mozilla Didn't Graduate From Design School.
The following snippets from [Improved Tab-Toolbar FF89 Proton+](https://www.reddit.com/r/FirefoxCSS/comments/nsczoo/improved_tabtoolbar_ff89_proton/) by [u/thereact0rr](https://www.reddit.com/user/thereact0rr/) do multiple things related to fixing Mozilla's bad tab spacing decisions.
<br />


**Reduce Spacing Between Pinned And Regular Tabs**
```css
/* Reduce Spacing Between Pinned And Regular Tabs */
#tabbrowser-tabs[haspinnedtabs]:not([positionpinnedtabs]) > #tabbrowser-arrowscrollbox > .tabbrowser-tab[first-visible-unpinned-tab] { 
    margin-inline-start: initial !important; 
}
```
![Before / After Image](https://imgur.com/M0fo3ce)






<br />
<br />
<br />
<br />
<br />
<br />
<br />


```CSS
/*
╔════════════════════════════════════════════════[─]═[□]═[×]═╗
║ Murder Proton Tab Spacing??? (Wtf Mozilla)                 ║
╚════════════════════════════════════════════════════════════╝
*/

    /* Reduce Spacing Between Pinned And Regular Tabs */
    #tabbrowser-tabs[haspinnedtabs]:not([positionpinnedtabs]) > #tabbrowser-arrowscrollbox > .tabbrowser-tab[first-visible-unpinned-tab] { 
        margin-inline-start: initial !important; 
    }

    /* Remove Space To Left Of Toolbar */
    .titlebar-spacer[type="pre-tabs"] {
        display: none !important;
    }

    /* Adds Small Space Before First Tab*/
    .tabbrowser-tab:first-child { padding-left: 4px !important; }
    #tabs-newtab-button, #TabsToolbar #new-tab-button { padding-right: 4px !important;}

/*══════════════════════════════════════════════════════════*/
```