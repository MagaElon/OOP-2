# OOP-2
OOP
class InvalidUsernameException(Exception):
    def __init__(self, message = "Username must be between 3 and 15 characters"):
        self.message = message
        super().__init__(self.message)
class GoogleSuite:
    def __init__(self, username):
        self.username = username
    def validateUserName(self):
        if len(self.username) < 4 or len(self.username) > 15:
            raise InvalidUsernameException()
        return True
try:
    user = GoogleSuite("KJ")
    user.validateUserName()
except InvalidUsernameException as e:
    print(e.message)
    
class InvalidSymbolLocationException(Exception):
    def __init__(self, message):
        self.message = message
        super().__init__(self.message)
def checkSymbolPosition(email):
    if email[-11] == '@':
        raise InvalidSymbolLocationException("the @ symbol to be found at the 11th character from the END of a string")
    return True
try:
    print(checkSymbolPosition("studentName2@depaul.edu"))
    print(checkSymbolPosition("longernamethistime243@depaul.edu"))
    print(checkSymbolPosition("personalaccount@gmail.com"))
except InvalidSymbolLocationException as e:
    print(e.message)

class Keyboard:
    def enterInformation(self):
        print("Typing on the keyboard")
class Screen:
    def display(self):
        print("Displaying on the screen")
class Laptop:
    def __init__(self, brand):
        self.brand = brand
        self.keyboard = Keyboard()
        self.screen = Screen()
    def userDevice(self):
        print(f"Using {self.brand} laptop")
        self.keyboard.enterInformation()
        self.screen.display()
laptop = Laptop("MAGA") 
laptop.userDevice()
