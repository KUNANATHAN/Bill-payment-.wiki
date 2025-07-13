# Bill Payment Portal
# Bill Payment Portal

A modern, responsive web application for collecting customer data and processing bill payments for mobile services and utilities in Sri Lanka.

## 🚀 Features

### Mobile Service Providers
- **Mobitel** - Sri Lanka's leading mobile operator
- **Dialog** - Premier telecommunications provider  
- **Hutch** - Innovative mobile solutions
- **Airtel** - Global telecommunications network

### Utility Providers
- **CEB** (Ceylon Electricity Board) - Electricity services
- **LECO** (Lanka Electricity Company) - Electricity services
- **NWSDB** (National Water Supply & Drainage Board) - Water services

### Customer Data Collection
- Full customer name and contact information
- Mobile number validation (10-digit format)
- Email address validation
- Package amount tracking for mobile services
- Account number collection for utilities
- Payment method selection

### Payment Features
- Real-time total calculation
- Multiple payment methods (Credit Card, Debit Card, Bank Transfer, Mobile Payment)
- Form validation with error messages
- Success confirmation modal
- Data export functionality

## 📁 Project Structure

```
bill-payment-portal/
├── index.html          # Main HTML file
├── styles.css          # CSS styling
├── script.js           # JavaScript functionality
└── README.md          # This file
```

## 🛠️ Setup Instructions

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- No additional software installation required

### Installation
1. Download or clone the project files
2. Open `index.html` in your web browser
3. The application will load immediately - no server setup required

### Running the Application
```bash
# Simply open index.html in your browser
# Or use a local server for development:
python -m http.server 8000
# Then visit http://localhost:8000
```

## 📋 Usage Guide

### For Customers
1. **Fill Personal Details**
   - Enter your full name
   - Provide your mobile number (10 digits)
   - Add your email address (optional)

2. **Mobile Service Payment**
   - Select your mobile service provider
   - Enter the mobile number for payment
   - Specify the package amount

3. **Electricity Bill Payment**
   - Choose between CEB or LECO
   - Enter your account number
   - Specify the bill amount

4. **Water Bill Payment**
   - Select NWSDB as the water provider
   - Enter your account number
   - Specify the bill amount

5. **Payment Method**
   - Choose your preferred payment method
   - Enter card details if applicable

6. **Review and Submit**
   - Review the payment summary
   - Click "Calculate Total" to see breakdown
   - Submit the payment

### For Data Collection
The portal automatically collects and stores:
- Customer personal information
- Mobile service details and amounts
- Utility payment information
- Payment method preferences
- Transaction timestamps and IDs

## 🔧 Technical Features

### Form Validation
- Real-time field validation
- Mobile number format checking (10 digits)
- Email address validation
- Required field enforcement
- Visual error indicators

### Responsive Design
- Mobile-friendly interface
- Tablet and desktop optimized
- Adaptive layout for all screen sizes

### Data Export
- CSV format export functionality
- Complete customer data collection
- Transaction tracking

## 🎨 Design Features

### Modern UI/UX
- Gradient background design
- Card-based layout
- Smooth animations and transitions
- Professional color scheme
- Font Awesome icons

### User Experience
- Intuitive form flow
- Clear section organization
- Real-time feedback
- Success confirmations
- Loading states

## 📊 Data Collection Fields

### Customer Information
- Full Name
- Mobile Number
- Email Address

### Mobile Services
- Service Provider (Mobitel/Dialog/Hutch/Airtel)
- Mobile Number for Payment
- Package Amount

### Electricity Services
- Provider (CEB/LECO)
- Account Number
- Bill Amount

### Water Services
- Provider (NWSDB)
- Account Number
- Bill Amount

### Payment Information
- Payment Method
- Card Details (if applicable)
- Total Amount

## 🔒 Security Features

- Client-side form validation
- Secure data handling
- No sensitive data storage in browser
- Input sanitization
- XSS protection

## 🚀 Future Enhancements

### Planned Features
- Backend integration for real payment processing
- Database storage for customer data
- Admin dashboard for data management
- SMS/Email notifications
- Payment gateway integration
- Multi-language support

### Technical Improvements
- API integration
- User authentication
- Payment status tracking
- Receipt generation
- Advanced analytics

## 📞 Support

For technical support or feature requests:
- Review the code comments in `script.js`
- Check browser console for debugging information
- Ensure all files are in the same directory

## 📄 License

This project is open source and available under the MIT License.

## 🎯 Key Benefits

1. **Customer Data Collection**: Comprehensive collection of customer information for business intelligence
2. **Payment Processing**: Streamlined payment workflow for multiple service providers
3. **User-Friendly**: Modern, responsive design that works on all devices
4. **Data Export**: Easy export of customer data for analysis
5. **Validation**: Robust form validation to ensure data quality
6. **Scalable**: Easy to extend with additional providers or payment methods

---

**Note**: This is a frontend demonstration application. For production use, integrate with proper backend services and payment gateways. 