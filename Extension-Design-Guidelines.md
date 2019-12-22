### Extension Design Guidelines
A view controller utilised by an extension (which was specified as ``mainClass`` in the Extension Plist) must be designed so it will look good to the user.
```obj-c
[mainClass init];
[mainClass loadView];
[mainClass viewDidLoad];
UIView *extensionView = mainClass.view; // The view must be fully initialised and ready to be displayed by this time
```

Rules:
- The view must be able to be resized and look good on all display sizes (iPhone SE -> iPhone XS Max).
- ``self.view`` must be a **UIView** with **no background colour, effects, or image**.
- Code must be clean and not resource intensive.
- User-defining details must not be shared on the extension view as this displays on the Lock Screen.