## Drop Down Button Properties

***amountOfDrops*** (CGFloat)

Tells the button how far to drop down. A drop is the height of the unopened button.

***animationDuration*** (Float)

Tells the button how many seconds it will take to open or close

***dataArray*** (NSArray Read-Only)

An array supplied to the button to populate with items. Set by calling the -setDataArray method.

***delegate*** (NSObject)

The object that acts as the delegate of the drop down button.

***isChecklist*** (BOOL)

Tells the button whether it should allow multiple sections using a checklist.

***isOpen*** (BOOL Read-Only) 

Tells whether the button is currently open (dropped down) or closed  

## Drop Down Button Methods

**-(void)closeWhenTapOff**  
**func closeWhenTapOff()**

Closes the button if it is open

**-(void)setBorderColor:(UIColor *)color ofWidth:(CGFloat)width**  
**func borderAndArrowColor(color:UIColor, ofWidth width:CGFloat)**

Sets the border color of the button with supplied UIColor

**-(void)setArrowColor:(UIColor *)color ofWidth:(CGFloat)width**  
**func arrowColor(color:UIColor, ofWidth width:CGFloat)**

Sets the arrow color within the button with supplied UIColor

**-(void)setBorderAndArrowColor:(UIColor *)color ofWidth:(float)width**  
**func borderAndArrowColor(color:UIColor, ofWidth width:CGFloat)**

Sets the border and arrow color of the button if they are the same

**-(void)setDataSource:(NSArray *)tableArray isCheckList:(BOOL)isCheckList**  
**func setDataSource(array: NSArray, isCheckList checkList:Bool)**

Sets the NSArray to be used to populate the button and the boolean to tell whether it should allow multiple selections

## Drop Down Button Delegate Methods

### Required 

**-(BOOL)gestureRecognizer:(UIGestureRecognizer *)gestureRecognizer shouldReceiveTouch:(UITouch *)touch**  
**func gestureRecognizer(gestureRecognizer: UIGestureRecognizer, shouldReceiveTouch touch: UITouch) -> Bool**

Used to prevent any other gesture recognizers from interrupting the drop down functionality. Must return false for any taps touches going to the drop down button.

### Optional

**-(void)dropDownButtonDidAnimate:(DropDownButton *)dropDownButton**  
**func dropDownButtonSwiftDidAnimate(dropDownButton: DropDownButtonSwift)**

Tells when the button has finished animating.

**-(void)dropDownButton:(DropDownButton *)dropDownbutton selectedButtonAtIndex:(NSInteger)index**  
**func dropDownButtonSwift(dropDownButton:DropDownButtonSwift, selectedButtonAtIndex index:NSInteger)**

Tells which index of the dataArray has been selected.

**-(void)dropDownButton:(DropDownButton *)dropDownbutton deselectedButtonAtIndex:(NSInteger)index**  
**func dropDownButtonSwift(dropDownButton:DropDownButtonSwift, deselectedButtonAtIndex index:NSInteger)** 

Tells which index of the dataArray has been deselected.



