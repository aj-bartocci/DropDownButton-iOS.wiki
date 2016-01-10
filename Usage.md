
**Drop Down Button Properties**

***amountOfDrops*** (CGFloat)

Tells the button how far to drop down. A drop is the height of the unopened button.

***dataArray*** (NSArray Read-Only)

An array supplied to the button to populate with items. Set by calling the -setDataArray method.

***delegate*** (NSObject)

The object that acts as the delegate of the drop down button.

***isChecklist*** (BOOL)

Tells the button whether it should allow multiple sections using a checklist.

***isOpen*** (BOOL Read-Only) 

Tells whether the button is currently open (dropped down) or closed  



**Drop Down Button Methods**

**-closeWhenTapOff**

Closes the button if it is open

**-setBorderColor:(UIColor *)color**

Sets the border color of the button

**-setArrowColor:(UIColor *)color**

Sets the arrow color within the button

**-setBorderAndArrowColor:(UIColor *)color ofWidth:(float)width**

Sets the border and arrow color of the button if they are the same

**-setDataSource:(NSArray *)tableArray isCheckList:(BOOL)isCheckList**

Sets the array to be used to populate the button and whether it should allow multiple selections

**Example Usage**

In order to use the buttons in the project you'll need to add the appropriate files. For Objective-C add the DropDownButton.h and DropDownButton.m files and import DropDownButton.h into your file. For Swift add the DropDownButtonSwift.swift file. The drop down buttons subclass the UIButton class. Don't forget to add the delegate to your class in order to get drop down button delegate calls.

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
    [dropButton setBorderColor:[UIColor orangeColor]];
    [dropButton setBorderWidth:2.0];
    [dropButton setArrowColor:[UIColor orangeColor]];
    [dropButton setArrowWidth:2.0];
    [dropButton setBorderAndArrowColor:[UIColor orangeColor] ofWidth:2.0];
    dropButton.amountOfDrops = 4;
 
    // Swift
    dropButton.setTitle("YOUR_TITLE", forState: UIControlState.Normal)
    dropButton.setTitleColor(UIColor.orangeColor(), forState: UIControlState.Normal)
    dropButton.backgroundColor = UIColor.whiteColor()
    dropButton.borderColor(UIColor.orangeColor())
    dropButton.borderWidth(2.0)
    dropButton.arrowColor(UIColor.orangeColor())
    dropButton.arrowWidth(2.0)
    dropButton.borderAndArrowColor(UIColor.orangeColor(), ofWidth: 2.0)
    dropButton.amountOfDrops = 4

Because the drop down button is a subclass of the UIButton class you can see that customizing the title and background color is the same. If the drop down button's border color or line width will be different than the arrow you can set the values separately. If your drop down button will have the same color border and arrow of the same line width you can set them both at once using the borderAndArrowColor method. The amountOfDrops property allows you to set how far the button will drop. A drop is the height of the button's frame before it is opened. This means that the smallest amount of drops possible is 2, otherwise there would be no drop down. 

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

These optional delegate methods allow you to see which item was selected by your button. When you set populate the button with an array the button retains this array for you to check later. The dataArray property of the drop down button allows you easily to check which item was selected by using the index that is returned from selectedButttonAtIndex and deselectedButtonAtIndex methods. The dropDownButtonDidAnimate method tells you when the button has finished animating to open or closed.


    