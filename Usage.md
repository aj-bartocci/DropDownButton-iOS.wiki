In order to use the buttons in the project you'll need to add the appropriate files. For Objective-C add the DropDownButton.h and DropDownButton.m files. For Swift add the DropDownButtonSwift.swift file. The drop down buttons subclass the UIButton class. Don't forget to add the delegate to your class in order to get drop down button delegate calls.

**Initialization**

    // Objective-C
    DropDownButton *dropButton = [[DropDownButton alloc]initWithFrame:CGRectMake(x, y, width, height)];
    dropButton.delegate = self;
    // Swift
    let dropButton = DropDownButtonSwift(frame: CGRectMake(x, y, width, height))
    dropButton.delegate = self

**Button Type**

    // Objective-C
    // Creates a drop down button for selecting one item at a time
    [dropButton setDataSource:YOUR_ARRAY isCheckList:false];
    // Creates a drop down button checklist for selection multiple items
    [dropButton setDataSource:YOUR_ARRAY isCheckList:true];

    // Swift
    // Creates a drop down button for selecting one item at a time
    dropButton.setDataSource(YOUR_ARRAY, isCheckList: false)
    // Creates a drop down button checklist for selection multiple items
    dropButton.setDataSource(YOUR_ARRAY, isCheckList: true)

The drop down buttons can select a single item or they can be a checklist that selects multiple items. In order to populate a drop down button with items you need to supply an NSArray. The isCheckList parameter is a boolean that tells the button whether it should be a checklist or not.

**Customization**

    // Objective-C
    [dropButton setTitle:@"Drop Button" forState:UIControlStateNormal];
    [dropButton setTitleColor:[UIColor orangeColor] forState:UIControlStateNormal];
    [dropButton setBackgroundColor:[UIColor whiteColor]];
    [dropButton setBorderColor:[UIColor orangeColor]];
    [dropButton setBorderWidth:2.0];
    [dropButton setArrowColor:[UIColor orangeColor]];
    [dropButton setArrowWidth:2.0];
    [dropButton setBorderAndArrowColor:[UIColor orangeColor] ofWidth:2.0];
 
    // Swift
    dropButton.setTitle("YOUR_TITLE", forState: UIControlState.Normal)
    dropButton.setTitleColor(UIColor.orangeColor(), forState: UIControlState.Normal)
    dropButton.backgroundColor = UIColor.whiteColor()
    dropButton.borderColor(UIColor.orangeColor())
    dropButton.borderWidth(2.0)
    dropButton.arrowColor(UIColor.orangeColor())
    dropButton.arrowWidth(2.0)
    dropButton.borderAndArrowColor(UIColor.orangeColor(), ofWidth: 2.0)






    