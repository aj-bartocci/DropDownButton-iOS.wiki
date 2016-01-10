In order to use the buttons in the project you'll need to add the appropriate files. For Objective-C add the DropDownButton.h and DropDownButton.m files. For Swift add the DropDownButtonSwift.swift file. The drop down buttons subclass the UIButton class. 
 
    // Objective-C
    DropDownButton *dropButton = [[DropDownButton alloc]initWithFrame:CGRectMake(x, y, width, height)];
    // Swift
    let dropButton = DropDownButtonSwift(frame: CGRectMake(x, y, width, height))



