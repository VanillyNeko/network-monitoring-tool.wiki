# Home

Welcome to the Network Monitoring Dashboard documentation wiki. This is the main index for all available documentation.

**Repository:** [VanillyNeko/network-monitoring-tool](https://github.com/VanillyNeko/network-monitoring-tool)  
**Main README:** [View on GitHub](https://github.com/VanillyNeko/network-monitoring-tool/blob/main/README.md)

## 📚 Documentation Overview

### Getting Started

- **[Installation](Installation)** - Complete step-by-step installation guide
- **[Quick Start](#quick-start)** - Get up and running in 5 minutes

### Setup Guides

- **[Keycloak Setup](Keycloak-Setup)** - Complete guide to setting up Keycloak authentication
- **[Provider Setup](Provider-Setup)** - Configure T-Mobile, AT&T, UniFi, and other providers
- **[Discord Setup](Discord-Setup)** - Set up Discord webhook notifications
- **[PM2 Setup](PM2-Setup)** - Process management with PM2
- **[Embedding](Embedding)** - Embedding dashboard as widget/iframe

### Reference

- **[API Documentation](API)** - Complete API endpoint reference
- **[Configuration Reference](#configuration)** - All configuration options explained
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions

## 🚀 Quick Links

### For First-Time Users

1. Start with the [Installation](Installation) guide
2. Configure your first provider: [Provider Setup](Provider-Setup)
3. Set up PM2: [PM2 Setup](PM2-Setup)

### For Administrators

1. Set up authentication: [Keycloak Setup](Keycloak-Setup)
2. Configure notifications: [Discord Setup](Discord-Setup)
3. Review security: [Security Best Practices](#security)

### For Developers

1. API reference: [API Documentation](API)
2. Configuration options: [Configuration Reference](#configuration)
3. Contributing: See [main README](https://github.com/VanillyNeko/network-monitoring-tool/blob/main/README.md)

## 📖 Wiki Pages

- **[Home](Home)** - This page (documentation index)
- **[Installation](Installation)** - Complete installation guide
- **[Keycloak Setup](Keycloak-Setup)** - Keycloak authentication setup
- **[Provider Setup](Provider-Setup)** - Provider configuration guide
- **[Discord Setup](Discord-Setup)** - Discord webhook setup
- **[PM2 Setup](PM2-Setup)** - PM2 process management
- **[Embedding](Embedding)** - Embedding dashboard as widget/iframe
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[API](API)** - API endpoint documentation

## 🎯 Common Tasks

### Setting Up a New Installation

1. **[Installation](Installation)** - Complete installation steps
2. **[Provider Setup](Provider-Setup)** - Configure providers
3. **[PM2 Setup](PM2-Setup)** - Set up process management
4. **[Keycloak Setup](Keycloak-Setup)** - (Optional) Add authentication
5. **[Discord Setup](Discord-Setup)** - (Optional) Add notifications

### Adding a New Provider

1. Review [Provider Setup](Provider-Setup)
2. Find your provider's API endpoint
3. Add configuration to `config.json`
4. Test and verify

### Troubleshooting

1. Check [Troubleshooting](Troubleshooting) guide
2. Review application logs
3. Test API endpoints manually
4. Check configuration syntax

## 🔧 Configuration

### Main Configuration File

All configuration is in `config.json`. Key sections:

- **Providers** - Internet provider configurations
- **Discord** - Webhook notification settings
- **Keycloak** - Authentication settings
- **Session** - Session management
- **Monitoring** - Check intervals and ports

See individual setup guides for detailed configuration options.

## 🔐 Security

### Best Practices

1. **Keycloak Authentication**
   - Use HTTPS for Keycloak server
   - Rotate client secrets regularly
   - Use strong session secrets
   - Limit redirect URIs

2. **Discord Webhooks**
   - Keep webhook URLs secret
   - Use environment variables
   - Rotate webhooks periodically

3. **General Security**
   - Use strong session secrets
   - Keep config.json secure
   - Regular security updates
   - Monitor access logs

## 📊 Monitoring

### Dashboard Features

- Real-time status updates
- Multiple themes (Light, Dark, Anime)
- Role-based access control
- Comprehensive metrics display

### Metrics Collected

- Connection status
- Signal strength (RSRP, RSRQ, SINR)
- Device information
- Network statistics
- Performance metrics
- Gateway statistics

## 🆘 Getting Help

### Resources

1. **Documentation** - Review relevant guides
2. **Troubleshooting** - Check [Troubleshooting](Troubleshooting) guide
3. **Logs** - Review application logs
4. **GitHub Issues** - [Open an issue](https://github.com/VanillyNeko/network-monitoring-tool/issues) for bugs

### Before Asking for Help

- Check the troubleshooting guide
- Review application logs
- Verify configuration syntax
- Test API endpoints manually
- Check network connectivity

## 📝 Contributing

Contributions are welcome! See the [main README](https://github.com/VanillyNeko/network-monitoring-tool/blob/main/README.md) for contribution guidelines.

### Documentation Contributions

- Fix typos or errors
- Add missing information
- Improve clarity
- Add examples
- Translate to other languages

## 🔄 Updates

### Keeping Up to Date

- Check GitHub releases
- Review changelog
- Update dependencies: `npm update`
- Review breaking changes

### Migration Guides

When updating between versions, check for:
- Configuration changes
- API changes
- Breaking changes in dependencies

## 📞 Support

For issues, questions, or contributions:
- Open a [GitHub issue](https://github.com/VanillyNeko/network-monitoring-tool/issues)
- Review existing documentation
- Check troubleshooting guide
- Review logs for errors

---

**Repository:** [VanillyNeko/network-monitoring-tool](https://github.com/VanillyNeko/network-monitoring-tool)  
**Last Updated:** 2025-01-04  
**Documentation Version:** 1.0

