### Drop Down Button Properties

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

### Drop Down Button Methods

**-closeWhenTapOff**

Closes the button if it is open

**-setBorderColor:**

Sets the border color of the button with supplied UIColor

**-setArrowColor:**

Sets the arrow color within the button with supplied UIColor

**-setBorderAndArrowColor: ofWidth:**

Sets the border and arrow color of the button if they are the same

**-setDataSource: isCheckList:**

Sets the NSArray to be used to populate the button and the boolean to tell whether it should allow multiple selections

### Delegate Methods

-gestureRecognizer:(UIGestureRecognizer *)gestureRecognizer shouldReceiveTouch:(UITouch *)touch

Used to prevent any other gesture recognizers from interrupting the drop down functionality
