# Salesforce Projects - Environment Variables Setup Guide

## Overview

This project uses environment variables to securely manage sensitive information such as:
- Salesforce credentials and API tokens
- Email addresses
- Database connection strings
- API keys and secrets
- Configuration parameters

## Important Security Notes

Never commit `.env` files with real credentials to version control.

- `.env` files are listed in `.gitignore` and will NOT be tracked
- Only `.env.example` files should be committed to version control
- Always use environment variable placeholders in code instead of hardcoded values

## Setup Instructions

### 1. Copy Example to Local Environment

For each project, copy the example file to create your local `.env` file:

```bash
# Master environment file
cp .env.example .env

# Or for specific projects
cp Projects/.env.bank_account.example .env
cp Projects/.env.employee_management.example .env
cp Projects/.env.student_record.example .env
cp Projects/.env.college_management.example .env
cp Projects/.env.employee_lwc.example .env
cp Projects/.env.product_inventory.example .env
cp Projects/.env.email_notification.example .env
```

### 2. Fill in Your Actual Values

Open the `.env` file and replace all placeholder values with your actual credentials:

```bash
# Example .env file structure
SALESFORCE_USERNAME=your_actual_username@example.com
SALESFORCE_PASSWORD=your_actual_password
SALESFORCE_SECURITY_TOKEN=your_actual_token
EMAIL_NOTIFICATION_RECIPIENT=your_email@gmail.com
```

### 3. Never Commit `.env` Files

Make sure your `.env` files are in `.gitignore`:

```bash
# Verify .env is in .gitignore
cat .gitignore | grep "^\.env"
```

## Environment Variables by Project

### Global Salesforce Configuration
```env
SALESFORCE_DEV_LOGIN_URL=https://developer.salesforce.com
SALESFORCE_USERNAME=your_username@example.com
SALESFORCE_PASSWORD=your_password
SALESFORCE_SECURITY_TOKEN=your_token
```

### Bank Account System
```env
BANK_ACCOUNT_ACCOUNT_NUMBER=1001
BANK_ACCOUNT_HOLDER_NAME=Sample Name
BANK_ACCOUNT_HOLDER_EMAIL=sample@gmail.com
BANK_ACCOUNT_DEPARTMENT=Finance
```

### Employee Management System
```env
EMPLOYEE_ID=1
EMPLOYEE_NAME=Sample Name
EMPLOYEE_SAMPLE_EMAIL=employee@gmail.com
EMPLOYEE_DEPARTMENT=IT
```

### Student Record Management
```env
STUDENT_ID=1
STUDENT_NAME=John Doe
STUDENT_ROLL_NO=101
STUDENT_CLASS=10A
STUDENT_MOBILE_NO=+91-9876543210
```

### College Management System
```env
COLLEGE_MGMT_STUDENT_NAME=Student Name
COLLEGE_MGMT_FACULTY_NAME=Faculty Name
COLLEGE_MGMT_FACULTY_SALARY=50000
COLLEGE_MGMT_FACULTY_DEPARTMENT=IT
```

### Employee Management Lightning Web Component
```env
EMPLOYEE_LWC_NAME=Employee Name
EMPLOYEE_LWC_ID=2001
EMPLOYEE_LWC_SALARY=60000
EMPLOYEE_LWC_DEPARTMENT=Finance
```

### Product Inventory Management
```env
PRODUCT_SERIAL_NO=P001
PRODUCT_NAME=Product Name
PRODUCT_STOCK_QUANTITY=100
```

### Email Notification System
```env
EMAIL_NOTIFICATION_RECIPIENT=your_email@gmail.com
EMAIL_NOTIFICATION_SUBJECT=Default Subject
EMAIL_NOTIFICATION_BODY=Default Body
EMAIL_ATTACHMENT_FILENAME=test.txt
```

## Usage in Apex Code

### Example: Using Environment Variables in Apex

Before:
```apex
public class EmailController {
    public String toAddress = 'sample@example.com';
    public String subject = 'Test Email';
}
```

After:
```apex
public class EmailController {
    public String toAddress {get; set;}
    
    public EmailController() {
        String defaultEmail = System.getenv('EMAIL_NOTIFICATION_RECIPIENT');
        this.toAddress = defaultEmail != null ? defaultEmail : 'sample@example.com';
    }
}
```

## Best Practices

### Do:

- Use environment variable placeholders in all code
- Create `.env.example` files with dummy/template values
- Commit only `.env.example` files to git
- Document all environment variables needed
- Use meaningful variable names
- Separate sensitive values by project/environment
- Rotate credentials regularly
- Use strong, unique passwords

### Don't:

- Hardcode credentials in source code
- Commit `.env` files with real credentials
- Share `.env` files via email or chat
- Use the same credentials across different environments
- Store credentials in code comments
- Log sensitive information
- Use weak or default passwords

## How Environment Variables Work

In Salesforce Apex:

```apex
// Retrieve an environment variable
String value = System.getenv('VARIABLE_NAME');

// With fallback/default value
String value = System.getenv('VARIABLE_NAME') != null ? 
               System.getenv('VARIABLE_NAME') : 'DEFAULT_VALUE';
```

## Testing with Environment Variables

### Step 1: Set Up Local Environment
```bash
# Create .env file
cp .env.example .env

# Edit with your values
nano .env
```

### Step 2: Load Variables in Your Testing
Before executing code, ensure your .env values are properly configured.

### Step 3: Verify Sensitive Data is Not Logged
```bash
# Check that credentials don't appear in logs
grep -r "password\|token\|secret" debug_logs/ --exclude-dir=node_modules
```

## Troubleshooting

### Issue: Variables Not Loading
**Solution:** Ensure the variable name matches exactly (case-sensitive)
```apex
System.getenv('EMPLOYEE_NAME')  // Correct
System.getenv('employee_name')  // Wrong (case-sensitive)
```

### Issue: Committed `.env` File
**Solution:** If you accidentally committed `.env`, remove it:
```bash
# Remove from git history
git rm --cached .env
git commit -m "Remove .env file with credentials"

# Regenerate your credentials (critical!)
# Change all passwords, tokens, API keys in the .env file
```

### Issue: Too Many Different .env Files
**Solution:** Use a single master `.env` and load project-specific vars as needed:
```bash
# Load common variables
source .env

# Then set project-specific ones if needed
export PROJECT_SPECIFIC_VAR="value"
```

## File Structure

```
/Salesforce
├── .env.example              # Global template (commit this)
├── .env                      # Local credentials (DO NOT COMMIT)
├── .gitignore               # Configured to ignore .env files
├── README.md                # This file
├── Projects/
│   ├── .env.bank_account.example
│   ├── .env.employee_management.example
│   ├── .env.student_record.example
│   ├── .env.college_management.example
│   ├── .env.employee_lwc.example
│   ├── .env.product_inventory.example
│   └── .env.email_notification.example
└── [Project Files]
```

## References

- [Salesforce Environment Variables Documentation](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_env_mgmt.htm)
- [OWASP - Sensitive Data Exposure](https://owasp.org/www-project-top-ten/)
- [12 Factor App - Config](https://12factor.net/config)

## Questions or Issues?

If you encounter issues with environment variables:

1. Check `.env.example` for the correct variable names
2. Verify `.env` file is in `.gitignore`
3. Ensure no credentials are hardcoded in source files
4. Review the `.gitignore` patterns to ensure they cover all sensitive files

---

**Last Updated:** 2024
**Security Level:** Sensitive - Handle with care
