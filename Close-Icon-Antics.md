Brave's Close Icons are circular, don't always show up and are just odd in general. They don't even have even padding on the right side. This is my attempt to add these to firefox.
<br/>
### Step 1: Kill The Close Icon.
```CSS
/* Kill Close Button. (Don't Worry, It Comes Back Later) */
#TabsToolbar .close-icon {
    display: none !important;
}
```
### Step 2: Bring It Back, But Only For Selected Tabs.
```CSS
/* Always Show Close Icon - Selected Tabs */
#TabsToolbar .tabbrowser-tab[selected]:not([pinned]) .close-icon {
    display: inline-block !important;
}
```
### Step 3: Make Close Icon Appear When You Hover Over Un-Selected Tabs.
```CSS
/* Show Close Icon On Hover - Unfoucused Tabs */
/* Thanks u/9hp71n */
#TabsToolbar .tabbrowser-tab:not([pinned]):hover .close-icon {
    display: inline-block !important;
}
```
### Step 4: Make That Boi Circular.
```CSS
/* Make Close Icon Hitbox Circular */
.close-icon {
    border-radius: 100px !important;
    padding: 2px !important;
    width: 15px !important;
    height: 15px !important;
}
```
![Before / After -Round Close Button](https://i.imgur.com/739d4Uu.png)
### Step 5: Fix Brave's Stupid Padding. _⚖️ Optional ⚖️_
```CSS
/*⚖️ OPTIONAL ⚖️
Makes Close Tab Button Have Even Padding On Right
On By Default.*/
    
.tab-close-button {
    margin-inline-end: 0px !important;
}
```
![Before / After - Fix Brave's Stupid Padding](https://i.imgur.com/V3vBKHe.png)

<br />
<br />

## Full Code Snippet
```CSS
/*
╔════════════════════════════════════════════════[─]═[□]═[×]═╗
║ Close Icon Things                                          ║
╚════════════════════════════════════════════════════════════╝
*/

    /* Kill Close Button. (Don't Worry, It Comes Back Later) */
    #TabsToolbar .close-icon {
        display: none !important;
    }
  
    /* Always Show Close Icon - Selected Tabs */
    #TabsToolbar .tabbrowser-tab[selected]:not([pinned]) .close-icon {
        display: inline-block !important;
    }
  
    /* Show Close Icon On Hover - Unfoucused Tabs */
    /* Thanks u/9hp71n */
    #TabsToolbar .tabbrowser-tab:not([pinned]):hover .close-icon {
        display: inline-block !important;
    }
  
    /* Make Close Icon Hitbox Circular */
    .close-icon {
        border-radius: 100px !important;
        padding: 2px !important;
        width: 15px !important;
        height: 15px !important;
    }
  
    /*⚖️ OPTIONAL ⚖️
        Makes Close Tab Button Have Even Padding On Right
        On By Default.*/
    
    .tab-close-button {
        margin-inline-end: 0px !important;
    }
  
/*══════════════════════════════════════════════════════════*/
```