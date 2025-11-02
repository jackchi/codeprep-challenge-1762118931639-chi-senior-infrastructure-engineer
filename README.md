# codeprep-challenge-1762118931639-chi-senior-infrastructure-engineer

# Coding Challenge

## Problem Description
Jack, as part of your application for the Senior Infrastructure Engineer position, you are required to demonstrate your advanced skills in infrastructure automation and troubleshooting. This challenge is designed to assess your capabilities at a senior level.

## Requirements
- Analyze the provided infrastructure configuration files.
- Identify and resolve any issues that may cause deployment failures.
- Implement a basic infrastructure deployment script using a chosen configuration management tool (e.g., Ansible, Terraform).
- Ensure the code is well-commented and follows best practices.

## Technical Specifications  
- Language: Python or Bash for scripting.
- Configuration Management: Ansible or Terraform.
- Time Limit: 90 minutes.
- The final solution should be deployable in a simulated environment.

## Starter Files

### File 1: `deploy_infrastructure.py`
```python
import os

def validate_configuration(config):
    if "server" not in config:
        raise ValueError("Missing server configuration")
    if "port" not in config:
        raise ValueError("Missing port configuration")
    return True

def deploy(config):
    try:
        validate_configuration(config)
        print(f"Deploying to {config['server']} on port {config['port']}")
        # Simulating deployment logic
        os.system(f"ssh {config['server']} -p {config['port']} 'echo Deployment successful'")
    except Exception as e:
        print(f"Deployment failed: {e}")

if __name__ == "__main__":
    config = {
        "server": "192.168.1.10",
        "port": 22
    }
    deploy(config)
```

### File 2: `ansible_playbook.yml`  
```yaml
---
- name: Deploy Application
  hosts: all
  tasks:
    - name: Ensure application is installed
      apt:
        name: my_application
        state: present
    - name: Start application service
      service:
        name: my_application
        state: started
```

### File 3: `config.json`
```json
{
    "environment": "production",
    "server": "192.168.1.10",
    "database": {
        "host": "db.example.com",
        "user": "admin",
        "password": "securepassword"
    }
}
```

## Sample Data (if applicable)
- Sample configuration data in JSON format can be found in `config.json` above.

## Evaluation Criteria
- Correctness of the code and configuration files.
- Ability to identify and fix the issues.
- Code quality, including comments and readability.
- Timeliness of the submission.

## Submission Instructions
- Submit your completed scripts and configuration files in a ZIP format.
- Include a README file explaining your approach and any assumptions made during the challenge.