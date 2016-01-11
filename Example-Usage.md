
In order to use the buttons in the project you'll need to add the appropriate files. For Objective-C add the DropDownButton.h and DropDownButton.m files to your project and import DropDownButton.h into your header file. For Swift add the DropDownButtonSwift.swift file to your project. Don't forget to add the delegate to your class in order to get delegate calls from the drop down button.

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
    [dropButton setTitle:@"YOUR_TITLE" forState:UIControlStateNormal];
    [dropButton setTitleColor:[UIColor orangeColor] forState:UIControlStateNormal];
    [dropButton setBackgroundColor:[UIColor whiteColor]];
    [dropButton setBorderColor:[UIColor orangeColor] ofWidth:2.0];
    [dropButton setArrowColor:[UIColor orangeColor] ofWidth:2.0];
    // Or set both if color and width are going to be the same
    [dropButton setBorderAndArrowColor:[UIColor orangeColor] ofWidth:2.0];
    dropButton.amountOfDrops = 4;
    dropButton.animationDuration = 0.25;
 
    // Swift
    dropButton.setTitle("YOUR_TITLE", forState: UIControlState.Normal)
    dropButton.setTitleColor(UIColor.orangeColor(), forState: UIControlState.Normal)
    dropButton.backgroundColor = UIColor.whiteColor()
    dropButton.borderColor(UIColor.orangeColor(), ofWidth: 2.0)
    dropButton.arrowColor(UIColor.orangeColor(), ofWidth: 2.0)
    // Or set both if color and width are going to be the same
    dropButton.borderAndArrowColor(UIColor.orangeColor(), ofWidth: 2.0)
    dropButton.amountOfDrops = 4
    dropButton.animationDuration = 0.25

Because the drop down button is a subclass of the UIButton class you can see that customizing the title and background color is the same. If the drop down button's border color or line width will be different than the arrow you can set the values separately. If your drop down button will have the same color border and arrow of the same line width you can set them both at once using the borderAndArrowColor method. The amountOfDrops property allows you to set how far the button will drop. A drop is the height of the button's frame before it is opened. This means that the smallest amount of drops possible is 2, otherwise there would be no drop down. The animationDuration property is how long the button will take to animate to open or closed.

**Manually Closing The Button**

    // Objective-C
    [dropButton closeWhenTapOff];

    // Swift
    dropButton.closeWhenTapOff()

Calling closeWhenTapOff allows you to manually close the button if it is open. I have found that I like to close the drop down buttons if the user taps somewhere else on the screen.  In order to do so you need to add a gesture recognizer that can tell when the user has tapped away from the button. This creates a problem because the gesture recognizer overrides the taps that would be going to the button in order to select from the drop down. In order to avoid this you need to intercept the taps that the gesture recognizer is getting and return false if your button is being tapped. It sounds more complicated than it really is. All you need to do is implement the UIGestureRecognizer delegate in your class.

**Required Delegate Methods**

    // Objective-C
    - (BOOL)gestureRecognizer:(UIGestureRecognizer *)gestureRecognizer shouldReceiveTouch:(UITouch *)touch {
        if ([touch.view isDescendantOfView:dropButton]) {
            return false;
        }
        return true;
    }

    // Swift
    func gestureRecognizer(gestureRecognizer: UIGestureRecognizer, shouldReceiveTouch touch: UITouch) -> Bool {
        if touch.view!.isDescendantOfView(dropButton) {
            return false
        }
        return true
    }

In order for everything to work correctly the delegate requires you to implement the gesture recognizer shouldReceiveTouch method. This allows you to ignore taps to your button from any other tap gestures, so that the button will work correctly.
    
**Optional Delegate Methods**

    // Objective-C
    - (void)dropDownButton:(DropDownButton *)button selectedButtonAtIndex: (NSInteger)index {
    	// Returns the index of the selected item which can be checked against the array that you set
        NSString *itemString = button.dataArray[index];
    }
    - (void)dropDownButton:(DropDownButton *)button deselectedButtonAtIndex: (NSInteger)index {
    	// Returns the index of the deselected item which can be checked against the array that you set
        NSString *itemString = button.dataArray[index];
    }
    - (void)dropDownButtonDidAnimate:(DropDownButton *)dropDownButton {
        // Tells you when the button has completed animating
    }

    // Swift
    func dropDownButtonSwift(dropDownButton: DropDownButtonSwift, selectedButtonAtIndex index: NSInteger) {
    	// Returns the index of the selected item which can be checked against the array that you set
        let itemString = dropDownButton.dataArray[index]
    }
    func dropDownButtonSwift(dropDownButton: DropDownButtonSwift, deselectedButtonAtIndex index: NSInteger) {
    	// Returns the index of the deselected item which can be checked against the array that you set
        let itemString = dropDownButton.dataArray[index]
    }
    func dropDownButtonSwiftDidAnimate(dropDownButton: DropDownButtonSwift) {
        // Tells you when the button has completed animating
    }

These optional delegate methods allow you to see which item was selected by your button. When you populate the button with an array the button retains this array for you to check later. The dataArray property of the drop down button allows you easily to check which item was selected by using the index that is returned from selectedButttonAtIndex and deselectedButtonAtIndex methods. The dropDownButtonDidAnimate method tells you when the button has finished animating whether opening or closing.


    