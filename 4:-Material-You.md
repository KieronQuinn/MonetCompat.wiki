To help you achieve a Material You themed app, MonetCompat also contains a few custom Views that implement Monet and follow the Material You styles currently seen in the Android 12 beta. All of the views are implemented in the sample app.

## MonetAppBarLayout / MonetCollapsingToolbar

MonetAppBarLayout & MonetCollapsingToolbar are custom Views, extending from AppBarLayout and CollapsingToolbarLayout respectively, that have a few changes:

* The expand/collapse text animation does not move to/from the collapsed Toolbar's title, instead fading between the two. 
* The large title has a static size, and does not change during the animation
* The collapsed toolbar has two background color states: transparent (expanded) and secondary background (collapsing/collapsed)

[Example video](https://i.imgur.com/QlsUL1b.mp4)

### Implementation

```xml
<com.kieronquinn.monetcompat.view.MonetAppBarLayout
	android:id="@+id/app_bar"
	android:layout_width="match_parent"
	android:layout_height="wrap_content"
	app:elevation="0dp"
	app:toolbarId="@id/toolbar">

	<com.kieronquinn.monetcompat.view.MonetCollapsingToolbar
		android:id="@+id/collapsing_toolbar"
		android:layout_width="match_parent"
		android:layout_height="200dp"
		app:maxLines="2"
		app:expandedTitleMarginEnd="16dp"
		app:expandedTitleMarginStart="16dp"
		app:layout_scrollFlags="scroll|exitUntilCollapsed|snap">

		<com.kieronquinn.monetcompat.view.MonetToolbar
			android:layout_width="match_parent"
			android:layout_height="?android:actionBarSize"
			android:outlineProvider="none"
			app:layout_collapseMode="pin"
			android:id="@+id/toolbar"/>

	</com.kieronquinn.monetcompat.view.MonetCollapsingToolbar>

</com.kieronquinn.monetcompat.view.MonetAppBarLayout>
```

> **Note:** MonetToolbar should ideally be used with MonetAppBarLayout/MonetCollapsingToolbar but is not a requirement. You can use a standard Toolbar if you wish. However, if you do use MonetToolbar, **do not** call `setupWithScrollableView(ScrollingView)` on it, as that will interfere with the collapsing functionality.

## MonetToolbar

MonetToolbar is a toolbar which has two background states: Window background (with no content below it) and secondary background * 0.95 transparency (with content behind). It can be attached to a RecyclerView or NestedScrollView by calling `setupWithScrollableView(ScrollingView)`, and will automatically animate between these two states depending on the scroll of the view. For this reason, you should put it in a FrameLayout (or ConstraintLayout, CoordinatorLayout, etc.) rather than a LinearLayout, and initially have the scrolling view *under* the toolbar.

[Example video](https://i.imgur.com/Xh2zukR.mp4)

### Implementation

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.coordinatorlayout.widget.CoordinatorLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical">

    <com.kieronquinn.monetcompat.view.MonetToolbar
        android:id="@+id/toolbar"
        android:layout_width="match_parent"
        android:layout_height="?android:actionBarSize"
        app:extraPadding="16dp" />

    <androidx.recyclerview.widget.RecyclerView
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:id="@+id/recyclerview" />

</androidx.coordinatorlayout.widget.CoordinatorLayout>
```
 
## MonetSwitch

MonetSwitch is an AppCompatSwitch that is styled to look like the "primary" switch in the Android 12 settings app:

[Example video](https://i.imgur.com/BBD49VF.mp4)

### Implementation

```xml
<com.kieronquinn.monetcompat.view.MonetSwitch
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:text="Switch" />
```

## Stretch Scroll Effect

In Android 12, scrolling views have a new overscroll effect, which stretches the contents of the view rather than showing a glow effect. MonetCompat provides an optional effect similar to this, which can be applied by calling `enableStretchOverscroll()` on a RecyclerView or NestedScrollView. 

[Example video](https://i.imgur.com/98PAsRs.mp4)

> **Note:** This effect is rendered in software, unlike in Android 12 where it is hardware rendered. It may therefore cause lag in some situations. It is also not recommended to use it on short lists, as the implementation does not cope well with direction changes, due to limitations in system code.
