# Outlook MCP Email Triage

A Model Context Protocol (MCP) server for intelligent email triage and management in Microsoft Outlook.

## Overview

This project provides an MCP server that enables AI assistants to help with email triage tasks in Outlook, including:

- Email classification and prioritization
- Automated email sorting and labeling
- Smart email response suggestions
- Meeting scheduling assistance
- Email analytics and insights

## Features

- **Intelligent Email Classification**: Automatically categorize emails by importance, type, and urgency
- **Smart Filtering**: Advanced filtering capabilities to organize your inbox
- **Response Suggestions**: AI-powered email response recommendations
- **Integration Ready**: Designed to work seamlessly with MCP-compatible AI assistants

## Installation

```bash
# Clone the repository
git clone https://github.com/stevei101/outlook-mcp-email-triage.git
cd outlook-mcp-email-triage

# Install dependencies
npm install

# Configure your Outlook API credentials
cp .env.example .env
# Edit .env with your credentials
```

## Configuration

1. Register your application with Microsoft Azure AD
2. Obtain the necessary API permissions for Outlook access
3. Configure your environment variables in `.env`

## Usage

```bash
# Start the MCP server
npm start

# The server will be available for MCP clients to connect
```

## API Endpoints

The MCP server exposes the following capabilities:

- `read_emails` - Retrieve emails from Outlook
- `classify_email` - Classify email importance and type
- `create_filter` - Create email filters and rules
- `suggest_response` - Generate response suggestions
- `schedule_meeting` - Schedule meetings based on email content

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

For questions and support, please open an issue on GitHub or contact [your-email@example.com].

## Roadmap

- [ ] Basic email reading and classification
- [ ] Advanced filtering rules
- [ ] Calendar integration
- [ ] Email analytics dashboard
- [ ] Multi-account support
- [ ] Mobile app integration