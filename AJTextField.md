# How to use AJTextField?
```ruby
#import "AJTextField.h"
```
* Create an AJTextField
```ruby
@property (weak, nonatomic) IBOutlet AJTextField *myTextfield;
```
* Textfield validation with required field
```ruby
By default isRequired value YES, you may override this value like myTextfield.isRequired = NO;
```
* To show error button on textfield when invalid
```ruby
myTextfield.presentInView = self.view;
```

#### Adding Validation Rules
- Regex validation
```
- (void)addRegex:(NSString *)stringRegex withMessage:(NSString *)message;
```
- Confirm equality check validation
```
- (void)addConfirmValidationTo:(AJTextField *)confirmTextfield withMessage:(NSString *)message;
```
- Use to perform validation on textfield
```
- (BOOL)isValid;
```
- Use to perform validation with regex on textfield
```
- (BOOL)isValidRegex;
```
- Use the `isValid` method to validate an instance:
```ruby
if ([myTextfield isValid])
   NSLog(@"Go ahead!");
else
   NSLog(@"Something went wrong!");
```