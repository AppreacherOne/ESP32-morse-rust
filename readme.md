# MORSE CODE ENCODER
## Documentation

The goal of this project was to create a morse code encoder, which will use a buzzer to beep the code.
I am using an ESP32 DevKit, with an active buzzer. It’s running native rust with the embassy framework for asynchronousness.
The code consists of two separate versions, one where the whole codebase is in a single file, and one where the actual beeping and calculations are stored in a different file. At first, the code initializes the embassy timer, then the pin (GPIO33 in the code, D33 on the ESP) for the buzzer to use. Then the user is able to set the WPM (words per minute), the speed of the “beeping”, and the message that will be converted to morse code. The external morse function takes care of converting, using a match statement for each letter (char variable) inside the &str varibale. The function takes 3 arguments: speed: u64 is the wpm we set at the beginning; text: &’static str is the message we set; and buzzer: Output<’static> is the reference to the buzzer pin, so the function can directly change change its state.
Since it’s a fairly simple project I’m not using any custom error handling, only the one rust’s compiler provides by default.

For the ordinary person, if the message if pre-set, it is as simple as plugging it to a power source, whether it is a battery or a 5V usb-c connector.
Upsides: ease of use; virtually no chance of failure; beginner friendliness.
Downsides: ordinary person can’t easily change the message as it would require having the original source code and flashing the ESP; very limited features; too simple for use other than of general joy and showoff.

The entire code was written by me.
