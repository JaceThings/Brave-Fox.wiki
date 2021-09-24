This is a long one. Making tabs look exactly like brave is easy, the hard part is making them function like Brave's, which I still haven't 100% gotten down. Here we go.

### Make Tab Colour Same As ToolBar (If You Aren't Using The Brave-Fox Theme)
```CSS
/* Make Tab Colour Same As ToolBar (If You Aren't Using The Brave-Fox Theme) */
:root {
    --lwt-selected-tab-background-color: var(--toolbar-bgcolor) !important;
}
```



### Turn Off New Tab Icon? (This Is An Option For Keyboard Power Users?)
```CSS
/*⚖️ OPTIONAL ⚖️
    Turn Off New Tab Icon 
    Off By Default */
.tabbrowser-tab[label^="New Tab"] .tab-icon-image {
    display: none;
}
```



### Add Space Between New Tab Button & Last Tab
```CSS
/* Add Space Between New Tab Button & Last Tab */
.toolbarbutton-1{
    margin-left: 9px !important;
}
```
****![Before / After - Space Between New Tab Button & Last Tab](https://i.imgur.com/ZD3nqzO.png)****



### Remove Stupid Black Line Under ToolBar
```CSS
/* Remove Stupid Black Line Under ToolBar */
:root {
    --chrome-content-separator-color: none !important;
}
```



### Tab Top Rounded Corners
```CSS
/* Set Value For Radius For Both Top Corners */
#tabbrowser-tabs { 
    --user-tab-rounding: 5px;
}

/* Adjust Tab Corner Shape */
.tab-background {
    border-radius: var(--user-tab-rounding) var(--user-tab-rounding) 0px 0px !important;
    margin-block: 1px 0 !important;
}
```
![Before / After - Tab Top Rounded Corners](https://i.imgur.com/a99Ouvm.png)



### Make New Tab Button Hitbox Not Take Up The Size Of Tab Bar
```CSS
/* Makes New Tab Button Hitbox Not Take Up The Size Of Tab Bar */
#TabsToolbar .toolbarbutton-1 > .toolbarbutton-icon,
#TabsToolbar .toolbarbutton-1 > .toolbarbutton-badge-stack {
    --toolbarbutton-inner-padding: 2px;
}
```



### Literally Slaughter Text From Pinnend Tabs
```CSS
/* Slaughter Text From Pinnend Tabs */
.tab-text[pinned] {
    display: none !important;
}
```



### Make Tab Name Semi-Bold When Selected
```CSS
/* Make Tab Name Semi-Bold When Selected */
.tab-text[selected] {
    font-weight: 600 !important;
}
```



### Add Padding To The Top Of The Browser When Not Maximized (Like Brave Does)
```CSS
/* Adds Padding To The Top Of The Browser When Not Maximized */
:root[sizemode="normal"] #tabbrowser-tabs {
    padding-top: 8px;
}
```



### Annihilate Padding Between Tabs
```CSS
/* Annihilate Padding Between Tabs */
.tabbrowser-tab {
    padding-left: 0 !important;
    padding-right: 0 !important;
}
```



### Make Hovering Over Inactive Tabs Have A Small Fade In Animation
```CSS
    /* Makes Hovering Over Inactive Tabs Have A Small Fade In */
    /* Thanks u/poorman3333 */
    .tabbrowser-tab:hover > .tab-stack > .tab-background:not([selected="true"]) {
        transition: 300ms !important;
    }
```

### Turn Off Tab Overflow _⚖️ Optional ⚖️_
```CSS
/*⚖️ OPTIONAL ⚖️
Turn Off Tab Overflow 
On By Default */
/* Thanks u/-SZCMAWO */
.tabbrowser-tab {
    min-width: 0px !important; 
}
.tab-content { 
    overflow: hidden !important;
}
```



### Changes Minimum Hight For Tabs
```CSS
/* Changes Minimum Hight For Tabs [Do Not Touch] */
#TabsToolbar,
#tabbrowser-tabs {
    --tab-min-height: 30px !important;
}
```



### Override Normal Density To Compact Density For Tabs.
Warning: This Snippet Contains Things I Don't Know The Use For 
```CSS
/*
╔════════════════════════════════════════════════[─]═[□]═[×]═╗
║ Override Normal Density To Compact Density For Tabs.       ║
║ I Have No Idea What What This Does, I Got It From          ║
║ https://www.userchrome.org/                                ║
╚════════════════════════════════════════════════════════════╝
*/

/* W h a t   d o e s   t h i s   d o */
#scrollbutton-up,
#scrollbutton-down {
    border-top-width: 0 !important;
    border-bottom-width: 0 !important;
}

/*Idk What This Does But This Was The Note Given:
"Set A Max Height Based On Min-height Plus Margin-block: 1px 0"
Don't Touch The "9px" Tho, That's What's "Perfect" From What I Tested */
#TabsToolbar,
#TabsToolbar > hbox,
#TabsToolbar-customization-target,
#tabbrowser-arrowscrollbox {
    max-height: calc(var(--tab-min-height) + 9px) !important;
}

/*══════════════════════════════════════════════════════════*/
```


### Tab Dividers
```CSS
/* Adds's Brave "Like" Tab Dividers */
/* Thanks u/It_Was_The_Other_Guy */
/* Thanks Again For Animation Version */
    .tabbrowser-tab::after {
        width: 1px;
        content: "";
        margin-left: 0px;
        display: -moz-box;
        background-image: linear-gradient(
            transparent 20%,
            color-mix(in srgb, currentColor 20%, transparent) 10%,
            color-mix(in srgb, currentColor 20%, transparent) 100%,
            transparent 80%
        );
        transition: opacity 300ms linear !important;
        }

        .tabbrowser-tab:hover::after,
        .tabbrowser-tab[beforehovered]::after,
        .tabbrowser-tab[selected]::after,
        .tabbrowser-tab[beforeselected-visible]::after {
            opacity: 0;
        }

/* ══════════ */
```




### Make Pinned Tabs Have One Size No Matter How Many Tabs Are Open
```CSS
/* Make Pinned Tabs Have One Size No Matter How Many Tabs Are Open */
.tabbrowser-tab[fadein][pinned] {  
    max-width: 41px !important;
    min-width: 41px !important;
}
```



### Get Rid Of Random New Tab Button Padding
```CSS
/* Get Rid Of Random New Tab Button Padding */
#tabs-newtab-button, #TabsToolbar #new-tab-button {
    padding-right: 0px !important;
}
```



### Make Selected Tabs Have A Minimum Size
```CSS
/* Make Selected Tabs Have A Minimum Size */
.tabbrowser-tab[selected][fadein]:not([pinned]) {  
    min-width: 50px !important;
}
```



### Make Tabs Have A Bigger Max Size To Match Brave's
```CSS
/* Makes Tabs Have A Bigger Max Size To Match Brave's */
.tabbrowser-tab[fadein]:not([pinned]) {  
    max-width: 245px !important;
}
```



### Set Mimimum Size For Hovered Non-Selected Tabs
```CSS
/* Mimimum Size For Hovered Non-Selected Tabs */
.tabbrowser-tab:not([pinned]):not([selected]):hover[fadein]{ 
    min-width: 50px !important;
    max-width: 245px !important;
}
```




















































































<br/>
<br/>

## Full Code Snippet
```CSS
/*
╔════════════════════════════════════════════════[─]═[□]═[×]═╗
║ Make Tabs Look More Like Brave                             ║
╚════════════════════════════════════════════════════════════╝
*/

    /* Make Tab Colour Same As ToolBar (If You Aren't Using The Brave-Fox Theme) */
    :root {
        --lwt-selected-tab-background-color: var(--toolbar-bgcolor) !important;
    }

    /*⚖️ OPTIONAL ⚖️
       Turn Off New Tab Icon 
       Off By Default */
    .tabbrowser-tab[label^="New Tab"] .tab-icon-image {
        display: none;
    }

    /* Add Space Between New Tab Button & Last Tab */
    .toolbarbutton-1{
        margin-left: 9px !important;
    }

    /* Remove Stupid Black Line Under ToolBar */
    :root {
        --chrome-content-separator-color: none !important;
    }

    /* Set Value For Radius For Both Top Corners */
    #tabbrowser-tabs { 
        --user-tab-rounding: 5px;
    }

    /* Adjust Tab Corner Shape */
    .tab-background {
        border-radius: var(--user-tab-rounding) var(--user-tab-rounding) 0px 0px !important;
        margin-block: 1px 0 !important;
    }

    /* Makes New Tab Button Hitbox Not Take Up The Size Of Tab Bar */
    #TabsToolbar .toolbarbutton-1 > .toolbarbutton-icon,
    #TabsToolbar .toolbarbutton-1 > .toolbarbutton-badge-stack {
        --toolbarbutton-inner-padding: 2px;
    }

    /* Slaughter Text From Pinnend Tabs */
    .tab-text[pinned] {
        display: none !important;
    }

    /* Make Tab Name Semi-Bold When Selected */
    .tab-text[selected] {
        font-weight: 600 !important;
    }

    /* Adds Padding To The Top Of The Browser When Not Maximized */
    :root[sizemode="normal"] #tabbrowser-tabs {
        padding-top: 8px;
    }

    /* Annihilate Padding Between Tabs */
    .tabbrowser-tab {
        padding-left: 0 !important;
        padding-right: 0 !important;
    }

    /* Makes Hovering Over Inactive Tabs Have A Small Fade In */
    /* Thanks u/poorman3333 */
    .tabbrowser-tab:hover > .tab-stack > .tab-background:not([selected="true"]) {
        transition: 300ms !important;
    }

    /*⚖️ OPTIONAL ⚖️
       Turn Off Tab Overflow 
       On By Default */
    /* Thanks u/-SZCMAWO */
    .tabbrowser-tab {
        min-width: 0px !important; 
    }
    .tab-content { 
        overflow: hidden !important;
    }

    /* Changes Minimum Hight For Tabs [Do Not Touch] */
    #TabsToolbar,
    #tabbrowser-tabs {
        --tab-min-height: 30px !important;
    }

    /*
    ╔════════════════════════════════════════════════[─]═[□]═[×]═╗
    ║ Override Normal Density To Compact Density For Tabs.       ║
    ║ I Have No Idea What What This Does, I Got It From          ║
    ║ https://www.userchrome.org/                                ║
    ╚════════════════════════════════════════════════════════════╝
    */

        /* W h a t   d o e s   t h i s   d o */
        #scrollbutton-up,
        #scrollbutton-down {
            border-top-width: 0 !important;
            border-bottom-width: 0 !important;
        }

        /*Idk What This Does But This Was The Note Given:
        "Set A Max Height Based On Min-height Plus Margin-block: 1px 0"
        Don't Touch The "9px" Tho, That's What's "Perfect" From What I Tested*/
        #TabsToolbar,
        #TabsToolbar > hbox,
        #TabsToolbar-customization-target,
        #tabbrowser-arrowscrollbox {
            max-height: calc(var(--tab-min-height) + 9px) !important;
        }

    /*══════════════════════════════════════════════════════════*/



    /* Adds's Brave "Like" Tab Dividers */
    /* Thanks u/It_Was_The_Other_Guy */
    /* Thanks Again For Animation Version */
        .tabbrowser-tab::after {
            width: 1px;
            content: "";
            margin-left: 0px;
            display: -moz-box;
            background-image: linear-gradient(
                transparent 20%,
                color-mix(in srgb, currentColor 20%, transparent) 10%,
                color-mix(in srgb, currentColor 20%, transparent) 100%,
                transparent 80%
        );
            transition: opacity 300ms linear !important;
        }

        .tabbrowser-tab:hover::after,
        .tabbrowser-tab[beforehovered]::after,
        .tabbrowser-tab[selected]::after,
        .tabbrowser-tab[beforeselected-visible]::after {
            opacity: 0;
        }
    /* ══════════ */

    /* Make Pinned Tabs Have One Size No Matter How Many Tabs Are Open */
    .tabbrowser-tab[fadein][pinned] {  
        max-width: 41px !important;
        min-width: 41px !important;
    }

    /* Get Rid Of Random New Tab Button Padding */
    #tabs-newtab-button, #TabsToolbar #new-tab-button {
        padding-right: 0px !important;
    }

    /* Make Selected Tabs Have A Minimum Size */
    .tabbrowser-tab[selected][fadein]:not([pinned]) {  
        min-width: 50px !important;
    }

    /* Makes Tabs Have A Bigger Max Size To Match Brave's */
    .tabbrowser-tab[fadein]:not([pinned]) {  
        max-width: 245px !important;
    }
  
    /* Mimimum Size For Hovered Non-Selected Tabs */
    .tabbrowser-tab:not([pinned]):not([selected]):hover[fadein]{ 
        min-width: 50px !important;
        max-width: 245px !important;
    }
  
/*══════════════════════════════════════════════════════════*/
```