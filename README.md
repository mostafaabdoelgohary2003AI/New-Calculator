<p align="center"><img src="assets/logo.png" width="128" alt="New-Calculator logo"></p>

# Calculator

A sleek, fully functional calculator built with HTML, CSS, and JavaScript. Performs all basic arithmetic operations with a clean, user-friendly interface.

## Features

- **Basic Arithmetic Operations**: Addition, subtraction, multiplication, division
- **Advanced Functions**: Percentage calculations, decimal operations
- **User-Friendly Controls**:
  - Clear all (AC) button
  - Delete last entry (DEL) button
  - Double zero (00) for quick entry
- **Responsive Design**: Works on desktop and mobile devices
- **Clean Interface**: Modern button layout with clear visual hierarchy
- **Real-time Display**: Instant feedback for all operations
- **Error Handling**: Prevents invalid operations

## Technologies Used

- **HTML5**: Structure and layout
- **CSS3**: Styling and responsive design
- **Vanilla JavaScript**: Logic and functionality (no frameworks required)

## File Structure

```
New-Calculator-main/
├── index.html          # Main calculator interface
├── css/
│   └── style.css       # Stylesheet for calculator design
└── js/
    └── main.js         # JavaScript logic and functionality
```

## Installation

1. Clone or download this repository
2. Open `index.html` in your web browser
3. No additional setup required - runs entirely in the browser!

## Usage

### Basic Operations
- **Numbers**: Click number buttons (0-9) to input values
- **Operations**: Use +, -, *, / for arithmetic operations
- **Equals**: Press = to calculate the result
- **Decimal**: Use . for decimal numbers

### Special Functions
- **AC (All Clear)**: Clears the entire display and resets calculator
- **DEL (Delete)**: Removes the last entered character
- **%**: Converts the current number to percentage (divides by 100)
- **00**: Quick input for double zeros

### Example Calculations
```
Basic: 5 + 3 = 8
Decimal: 3.14 * 2 = 6.28
Percentage: 50 % = 0.5
Complex: 100 / 4 + 25 = 50
```

## Features in Detail

### Input Handling
- Prevents multiple operators in sequence
- Validates input to avoid calculation errors
- Handles decimal point placement correctly

### Display Management
- Real-time updates as you type
- Clear visual feedback for all operations
- Maintains calculation history until cleared

### Button Interactions
- Visual feedback on button press
- Responsive design for touch devices
- Keyboard support for enhanced usability

## Browser Compatibility

- ✅ Chrome
- ✅ Firefox  
- ✅ Safari
- ✅ Edge
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)
- ✅ Internet Explorer 11+

## Customization

### Styling
- Modify `css/style.css` to change colors, fonts, and layout
- Update button styles for different themes
- Adjust responsive breakpoints for mobile optimization

### Functionality
- Extend `js/main.js` to add more advanced operations
- Add scientific calculator functions
- Implement memory storage features
- Add calculation history

### Example Extensions
```javascript
// Add square root function
case "√":
    output = Math.sqrt(parseFloat(output));
    break;

// Add power function  
case "^":
    // Implementation for exponentiation
    break;
```

## Technical Implementation

### JavaScript Logic
- Uses `eval()` for calculation processing
- Event delegation for button handling
- Clean separation of display and calculation logic

### CSS Design
- Grid layout for button arrangement
- Responsive design principles
- Modern visual styling with hover effects

### Security Considerations
- Input validation prevents code injection
- Limited eval() usage scope
- Safe handling of user input

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-feature`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/new-feature`)
5. Create a Pull Request

## Future Enhancements

- [ ] Scientific calculator functions
- [ ] Calculation history
- [ ] Memory storage (M+, M-, MR, MC)
- [ ] Keyboard input support
- [ ] Themes and color customization
- [ ] Unit conversion features

## License

This project is open source and available under the [MIT License](LICENSE).

## Author

Built with precision and passion for clean, functional web development. 
