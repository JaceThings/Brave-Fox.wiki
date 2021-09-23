The following snippets from [Improved Tab-Toolbar FF89 Proton+](https://www.reddit.com/r/FirefoxCSS/comments/nsczoo/improved_tabtoolbar_ff89_proton/) by [u/thereact0rr](https://www.reddit.com/user/thereact0rr/) do multiple things related to fixing Mozilla's bad tab spacing decisions.
<br />


### Reduce Spacing Between Pinned And Regular Tabs
```css
/* Reduce Spacing Between Pinned And Regular Tabs */
#tabbrowser-tabs[haspinnedtabs]:not([positionpinnedtabs]) > #tabbrowser-arrowscrollbox > .tabbrowser-tab[first-visible-unpinned-tab] { 
    margin-inline-start: initial !important; 
}
```
![Before / After Image](https://i.imgur.com/M0fo3ce.png)

<br />
<br />

### Remove Space To Left Of Toolbar
```css
/* Remove Space To Left Of Toolbar */
.titlebar-spacer[type="pre-tabs"] {
    display: none !important;
}
```
![Before / After - First Tab Indent](https://i.imgur.com/KJNLAsg.png)

<br />
<br />

### Remove Space To Left Of Toolbar
```css
/* Adds Small Space Before First Tab To Match Top Padding*/
.tabbrowser-tab:first-child { padding-left: 4px !important; }
#tabs-newtab-button, #TabsToolbar #new-tab-button { padding-right: 4px !important;}
```
![Before / After - Space Before First Tab To Match Top Padding](https://i.imgur.com/Oe0pRcv.png)

<br />
<br />

## Full Code Snippet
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

    /* Adds Small Space Before First Tab */
    .tabbrowser-tab:first-child { padding-left: 4px !important; }
    #tabs-newtab-button, #TabsToolbar #new-tab-button { padding-right: 4px !important;}

/*══════════════════════════════════════════════════════════*/
```