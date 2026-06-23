# Turbonomic OpenShift Installation - Swimflow Diagram Plan

## Overview
This document outlines the plan for creating a high-level swimflow diagram for installing IBM Turbonomic on Red Hat OpenShift using OperatorHub.

**Source**: https://www.ibm.com/docs/en/tarm/8.19.4?topic=turbonomic-installing-red-hat-openshift-using-operatorhub

## Swimlanes (Actors)

1. **Administrator** - The person performing the installation
2. **OpenShift Console** - Red Hat OpenShift web interface
3. **OperatorHub** - Operator marketplace within OpenShift
4. **Turbonomic Operator** - The operator managing Turbonomic lifecycle
5. **Database** - External database server (MariaDB/MySQL)
6. **Turbonomic Platform** - The deployed Turbonomic application

## Installation Phases

### Phase 1: Prerequisites (Columns 10-40)
- Configure remote database server
- Create OpenShift project/namespace
- Determine Security Context Constraints (SCC) UID range

### Phase 2: Operator Installation (Columns 50-80)
- Navigate to OperatorHub in OpenShift Console
- Search for "turbonomic"
- Select Turbonomic Platform Operator (Certified edition)
- Configure installation settings (update channel, namespace, approval strategy)
- Install operator
- Verify operator installation

### Phase 3: Instance Configuration (Columns 90-140)
- Navigate to installed operator
- Create Turbonomic instance
- Configure Custom Resource YAML:
  - Set version and repository
  - Configure external database connection
  - Set Security Context Constraints (fsGroup)
  - Configure nginx route settings
  - Optional: Configure private registry
  - Optional: Configure NFS storage
- Apply configuration

### Phase 4: Validation (Columns 150-170)
- Monitor pod deployment
- Verify all pods are running (1/1, 2/2 status)
- Check for any errors

### Phase 5: Access & Setup (Columns 180-220)
- Get route URL from OpenShift
- Access Turbonomic UI via browser
- Log in with credentials
- Set administrator password
- Optional: Activate license
- Optional: Add targets
- Optional: Create additional user accounts

## Detailed Node Mapping

### Administrator Lane
- `admin.review_reqs` (10) - Review installation requirements
- `admin.create_project` (20) - Create OpenShift project
- `admin.navigate_hub` (50) - Navigate to OperatorHub
- `admin.search` (60) - Search for Turbonomic
- `admin.select_operator` (70) - Select certified operator
- `admin.configure_install` (80) - Configure installation settings
- `admin.create_instance` (90) - Create Turbonomic instance
- `admin.edit_yaml` (100) - Edit Custom Resource YAML
- `admin.set_version` (110) - Set version and repository
- `admin.config_db` (120) - Configure database settings
- `admin.set_scc` (130) - Set Security Context Constraints
- `admin.config_route` (140) - Configure nginx route
- `admin.apply` (145) - Apply configuration
- `admin.monitor` (150) - Monitor deployment
- `admin.get_url` (180) - Get route URL
- `admin.login` (190) - Log in to UI
- `admin.set_password` (200) - Set admin password
- `admin.activate_license` (210) - Activate license (optional)
- `admin.add_targets` (220) - Add targets (optional)

### OpenShift Console Lane
- `console.ready` (10) - Console ready
- `console.show_projects` (20) - Show projects
- `console.project_created` (30) - Project created
- `console.show_scc` (35) - Display SCC UID range
- `console.show_hub` (50) - Display OperatorHub
- `console.show_results` (60) - Show search results
- `console.show_details` (70) - Show operator details
- `console.show_install` (80) - Show install form
- `console.show_apis` (90) - Show Provided APIs
- `console.show_yaml` (100) - Display YAML editor
- `console.show_status` (150) - Show deployment status
- `console.show_route` (180) - Display route information

### OperatorHub Lane
- `hub.catalog` (50) - Operator catalog
- `hub.filter` (60) - Filter operators
- `hub.provide_info` (70) - Provide operator info

### Turbonomic Operator Lane
- `operator.available` (70) - Operator available
- `operator.installing` (85) - Installing operator
- `operator.installed` (88) - Operator installed
- `operator.create_cr` (145) - Create Custom Resource
- `operator.deploy_pods` (148) - Deploy pods
- `operator.configure` (155) - Configure components
- `operator.create_route` (160) - Create OpenShift route
- `operator.ready` (170) - Operator ready

### Database Lane
- `db.setup` (15) - Setup database server
- `db.create_db` (25) - Create database
- `db.configure` (30) - Configure users and permissions
- `db.ready` (40) - Database ready
- `db.connect` (125) - Accept connection
- `db.store_data` (165) - Store application data

### Turbonomic Platform Lane
- `platform.pods_starting` (150) - Pods starting
- `platform.pods_running` (160) - All pods running
- `platform.services_ready` (170) - Services ready
- `platform.ui_available` (185) - UI available
- `platform.authenticated` (195) - User authenticated
- `platform.configured` (205) - Initial configuration complete
- `platform.operational` (220) - Fully operational

## Flow Connections

### Prerequisites Phase
- `admin.review_reqs` → `db.setup`
- `db.setup` → `db.create_db`
- `db.create_db` → `db.configure`
- `db.configure` → `db.ready`
- `admin.review_reqs` → `admin.create_project`
- `admin.create_project` → `console.show_projects`
- `console.show_projects` → `console.project_created`
- `console.project_created` → `console.show_scc`

### Operator Installation Phase
- `console.show_scc` → `admin.navigate_hub`
- `admin.navigate_hub` → `console.show_hub`
- `console.show_hub` → `hub.catalog`
- `hub.catalog` → `admin.search`
- `admin.search` → `hub.filter`
- `hub.filter` → `console.show_results`
- `console.show_results` → `admin.select_operator`
- `admin.select_operator` → `operator.available`
- `operator.available` → `console.show_details`
- `console.show_details` → `admin.configure_install`
- `admin.configure_install` → `console.show_install`
- `console.show_install` → `operator.installing`
- `operator.installing` → `operator.installed`

### Instance Configuration Phase
- `operator.installed` → `admin.create_instance`
- `admin.create_instance` → `console.show_apis`
- `console.show_apis` → `admin.edit_yaml`
- `admin.edit_yaml` → `console.show_yaml`
- `console.show_yaml` → `admin.set_version`
- `admin.set_version` → `admin.config_db`
- `admin.config_db` → `db.connect`
- `db.connect` → `admin.set_scc`
- `admin.set_scc` → `admin.config_route`
- `admin.config_route` → `admin.apply`
- `admin.apply` → `operator.create_cr`
- `operator.create_cr` → `operator.deploy_pods`

### Validation Phase
- `operator.deploy_pods` → `platform.pods_starting`
- `platform.pods_starting` → `admin.monitor`
- `admin.monitor` → `console.show_status`
- `console.show_status` → `platform.pods_running`
- `platform.pods_running` → `operator.configure`
- `operator.configure` → `operator.create_route`
- `operator.create_route` → `platform.services_ready`
- `platform.services_ready` → `db.store_data`
- `db.store_data` → `operator.ready`

### Access & Setup Phase
- `operator.ready` → `admin.get_url`
- `admin.get_url` → `console.show_route`
- `console.show_route` → `platform.ui_available`
- `platform.ui_available` → `admin.login`
- `admin.login` → `platform.authenticated`
- `platform.authenticated` → `admin.set_password`
- `admin.set_password` → `platform.configured`
- `platform.configured` → `admin.activate_license`
- `admin.activate_license` → `admin.add_targets`
- `admin.add_targets` → `platform.operational`

## Boxes (Phase Highlights)

### Box 1: Prerequisites
- Columns: 10-40
- Lanes: Administrator to Database
- Style: solid
- Color: blue
- Label: "Prerequisites"

### Box 2: Operator Installation
- Columns: 50-88
- Lanes: Administrator to Turbonomic Operator
- Style: solid
- Color: purple
- Label: "Install Operator"

### Box 3: Instance Configuration
- Columns: 90-148
- Lanes: Administrator to Database
- Style: dashed
- Color: green
- Label: "Configure Instance"

### Box 4: Validation
- Columns: 150-170
- Lanes: Administrator to Turbonomic Platform
- Style: solid
- Color: amber
- Label: "Validate Deployment"

### Box 5: Access & Setup
- Columns: 180-220
- Lanes: Administrator to Turbonomic Platform
- Style: dashed
- Color: indigo
- Label: "Access & Initial Setup"

## Notes

- `note above admin.review_reqs` - "Review installation requirements"
- `note above db.setup` - "MariaDB 10.6+ or MySQL 8.4+"
- `note above admin.create_project` - "Create namespace for Turbonomic"
- `note above console.show_scc` - "Note UID range (e.g., 1000680000)"
- `note above admin.search` - "Search: turbonomic"
- `note above admin.select_operator` - "Select Certified edition only"
- `note above admin.configure_install` - "Choose Stable channel"
- `note above operator.installing` - "Wait for installation"
- `note above admin.edit_yaml` - "Configure Custom Resource YAML"
- `note above admin.config_db` - "externalDbIP, dbPort, credentials"
- `note above admin.set_scc` - "fsGroup: <SCC UID from earlier>"
- `note above admin.config_route` - "nginx ingress configuration"
- `note above admin.monitor` - "Check pod status: 1/1, 2/2"
- `note above platform.pods_running` - "All pods running successfully"
- `note above admin.get_url` - "Networking > Routes"
- `note above admin.login` - "Default: administrator"
- `note above admin.activate_license` - "Optional: IBM License Service"
- `note above admin.add_targets` - "Optional: Connect to infrastructure"

## Diagram Configuration

```
diagram "Turbonomic Installation on Red Hat OpenShift" {
  columnSpacing 10
  theme light
  coloredNodes true
  nodeSize medium
}
```

## Implementation Notes

1. The diagram uses 6 swimlanes to show the interaction between different actors
2. The process flows left-to-right through 5 major phases
3. Column spacing of 10 provides clear separation between steps
4. Boxes highlight the major phases with different colors and styles
5. Notes provide additional context for key steps
6. The diagram emphasizes the operator-based installation approach
7. Database configuration is shown as a parallel prerequisite
8. Validation and access phases are clearly separated

## Next Steps

To implement this plan:
1. Switch to Code mode (or Advanced mode)
2. Create the file: `raves/swimflow-library/turbonomic/turbonomic-openshift-installation.swimflow`
3. Implement the diagram using the swimflow DSL syntax
4. Test the diagram rendering
5. Refine positioning and labels as needed