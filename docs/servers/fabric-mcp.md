# Fabric MCP Server

The Fabric MCP server is hosted at `https://mcp.equinix.com/fabric`. It is generally available to any Equinix Customer Portal user with Fabric access.

The tool reference is on the Equinix documentation site:

- [Fabric Tools](https://docs.equinix.com/equinix-api/mcp-servers/fabric-mcp-server)
- [Network Edge Tools](https://docs.equinix.com/equinix-api/mcp-servers/ne-mcp-tools)

For setup, see [Getting Started](../getting-started.md).

### ASNs

| Tool | Level | Description | API Reference |
| ----- | ----- | ----- | ----- |
| `create_asn` | Operator | [Internet Access] Create (provision) a new ASN. | [Create ASN](https://docs.equinix.com/api-catalog/fabricv4/#tag/ASNs/operation/createAsn) |
| `get_asn` | Viewer | [Internet Access] Retrieve full details of a single ASN by its UUID. | [Get ASN](https://docs.equinix.com/api-catalog/fabricv4/#tag/ASNs/operation/getAsnById) |
| `search_asns` | Viewer | [Internet Access] Search ASNs (Autonomous System Numbers) with filters, pagination and sort. | [Search ASNs](https://docs.equinix.com/api-catalog/fabricv4/#tag/ASNs/operation/searchAsns) |
| `update_asn_ownership_signature` | Operator | [Internet Access] Submit the signed RPKI challenge to complete PUBLIC_ASN ownership proof. | [Update ASN](https://docs.equinix.com/api-catalog/fabricv4/#tag/ASNs/operation/patchAsnById) |

### Accounts

| Tool | Level | Description | API Reference |
| ----- | ----- | ----- | ----- |
| `list_ne_accounts` | Viewer | [Network Edge] List the Network Edge (NE) accounts the user can order from in a metro and project. | [List Accounts by Metro](https://docs.equinix.com/api-catalog/network-edgev1/#tag/Availability-and-Metros/operation/getAccountsWithStatus) |

### Acl Templates

| Tool | Level | Description | API Reference |
| ----- | ----- | ----- | ----- |
| `list_acl_templates` | Viewer | [Network Edge] Retrieve Network Edge ACL (Access Control List) templates for the account. | [Get ACL Templates](https://docs.equinix.com/api-catalog/network-edgev1/#tag/ACL-Template/operation/getDeviceACLTemplate) |

### Application Domain

| Tool | Level | Description | API Reference |
| ----- | ----- | ----- | ----- |
| `create_application_domain` | Operator | [Application Connect] Create a new Equinix Fabric Application Domain. | [Create Domain](https://docs.equinix.com/api-catalog/fabricv4/#tag/Application-Domains/operation/createAppDomain) |
| `get_application_domain` | Viewer | [Application Connect] Retrieve details for a specific Fabric Application Domain by application domain ID. | [Get Domain](https://docs.equinix.com/api-catalog/fabricv4/#tag/Application-Domains/operation/getAppDomainByUuid) |
| `search_application_domains` | Viewer | [Application Connect] Get a list of user's application domains using search criteria. | [Search Domains](https://docs.equinix.com/api-catalog/fabricv4/#tag/Application-Domains/operation/searchAppDomains) |
| `update_application_domain` | Operator | [Application Connect] Update the description of an Equinix Fabric Application Domain. | [Update Domain](https://docs.equinix.com/api-catalog/fabricv4/#tag/Application-Domains/operation/updateAppDomainByUuid) |

### Application Link

| Tool | Level | Description | API Reference |
| ----- | ----- | ----- | ----- |
| `create_application_link` | Manager | [Application Connect] Create a new Equinix Fabric Application Link. | [Create Link](https://docs.equinix.com/api-catalog/fabricv4/#tag/Application-Links/operation/createAppLink) |
| `get_application_link` | Viewer | [Application Connect] Retrieve details for a specific Fabric Application Link by application link ID. | [Get Link](https://docs.equinix.com/api-catalog/fabricv4/#tag/Application-Links/operation/getAppLinkByUuid) |
| `search_application_links` | Viewer | [Application Connect] Get a list of user's application links using search criteria. | [Search Links](https://docs.equinix.com/api-catalog/fabricv4/#tag/Application-Links/operation/searchAppLinks) |
| `search_application_services_attached_to_link` | Viewer | [Application Connect] Search the application services attached to a Fabric Application Link. | [Search Attached Services for Link](https://docs.equinix.com/api-catalog/fabricv4/#tag/Application-Links/operation/searchAttachedAppServices) |
| `update_application_link` | Operator | [Application Connect] Update a single attribute of an Equinix Fabric Application Link. | [Update Link](https://docs.equinix.com/api-catalog/fabricv4/#tag/Application-Links/operation/updateAppLinkByUuid) |
| `update_application_link_service_attachment` | Manager | [Application Connect] Update the destination IP of an application service attached to a link. | [Update Service Attachment for Link](https://docs.equinix.com/api-catalog/fabricv4/#tag/Application-Links/operation/updateAppServiceAttachmentToAppLink) |

### Application Service

| Tool | Level | Description | API Reference |
| ----- | ----- | ----- | ----- |
| `create_application_service` | Operator | [Application Connect] Create a new Equinix Fabric Application Service. | [Create Service](https://docs.equinix.com/api-catalog/fabricv4/#tag/Application-Services/operation/createAppService) |
| `search_application_services` | Viewer | [Application Connect] Get a list of user's application services using search criteria. | [Search Services](https://docs.equinix.com/api-catalog/fabricv4/#tag/Application-Services/operation/searchAppServices) |
| `update_application_service` | Operator | [Application Connect] Update a single attribute of an Equinix Fabric Application Service. | [Update Service](https://docs.equinix.com/api-catalog/fabricv4/#tag/Application-Services/operation/updateAppServiceByUuid) |

### Application Subscription

| Tool | Level | Description | API Reference |
| ----- | ----- | ----- | ----- |
| `create_application_subscription` | Operator | [Application Connect] Create a new Equinix Fabric application subscription for application link and application service. | [Create Subscription](https://docs.equinix.com/api-catalog/fabricv4/#tag/Application-Subscriptions/operation/createAppSubscription) |
| `search_application_subscriptions` | Viewer | [Application Connect] Get a list of user's application subscriptions using search criteria. | [Search Subscriptions](https://docs.equinix.com/api-catalog/fabricv4/#tag/Application-Subscriptions/operation/searchAppSubscriptions) |
| `update_application_subscription` | Operator | [Application Connect] Update the source IP allow-list of an Equinix Fabric Application Subscription. | [Update Subscription](https://docs.equinix.com/api-catalog/fabricv4/#tag/Application-Subscriptions/operation/updateAppSubscriptionByUuid) |

### Backups

| Tool | Level | Description | API Reference |
| ----- | ----- | ----- | ----- |
| `list_virtual_device_backups` | Viewer | [Network Edge] List the backups of one Network Edge virtual device. | [Get Backups of Device](https://docs.equinix.com/api-catalog/network-edgev1/#tag/Device-Backup-and-Restore/operation/getDeviceBackups) |

### Cloud Routers

| Tool | Level | Description | API Reference |
| ----- | ----- | ----- | ----- |
| `create_router` | Manager | [Cloud Routing & Policy] Create a new Equinix Fabric Cloud Router. | [Create Router](https://docs.equinix.com/api-catalog/fabricv4/#tag/Cloud-Routers/operation/createCloudRouter) |
| `create_router_command` | Operator | [Cloud Routing & Policy] Initiate a PING or TRACEROUTE command on a Fabric Cloud Router by UUID. | [Get Commands](https://docs.equinix.com/api-catalog/fabricv4/#tag/Cloud-Routers/operation/getAllCloudRouterCommands) |
| `list_router_packages` | Viewer | [Cloud Routing & Policy] Retrieve all Fabric Cloud Router package available in Equinix Fabric. | [List Packages](https://docs.equinix.com/api-catalog/fabricv4/#tag/Cloud-Router-Packages/operation/getCloudRouterPackages) |
| `refresh_routes` | Viewer | [Cloud Routing & Policy] | [Create Route Table Action](https://docs.equinix.com/api-catalog/fabricv4/#tag/Cloud-Routers/operation/createCloudRouterAction) |
| `search_router_commands` | Viewer | [Cloud Routing & Policy] Search for commands (e.g., PING) on a Fabric Cloud Router using advanced filtering, sorting, and pagination. | [Search Commands](https://docs.equinix.com/api-catalog/fabricv4/#tag/Cloud-Routers/operation/searchCloudRouterCommands) |
| `search_routers` | Viewer | [Cloud Routing & Policy] Search for Equinix Fabric Cloud Routers using advanced filtering, sorting, and pagination. | [Search Routers](https://docs.equinix.com/api-catalog/fabricv4/#tag/Cloud-Routers/operation/searchCloudRouters) |
| `search_routes` | Viewer | [Cloud Routing & Policy] | [Search Routes](https://docs.equinix.com/fabric-cloud-router/fcr-api/manage-routing-tables-api/) |
| `update_router` | Manager | [Cloud Routing & Policy] Update a cloud router using enum-based update type selection. | [Update Router](https://docs.equinix.com/api-catalog/fabricv4/#tag/Cloud-Routers/operation/updateCloudRouterByUuid) |

### Company Profiles

| Tool | Level | Description | API Reference |
| ----- | ----- | ----- | ----- |
| `get_company_profile` | Viewer | [Marketplace & Discovery] Retrieve detailed information about a specific Equinix Fabric company profile by its UUID. | [Get Company Profile by ID](https://docs.equinix.com/api-catalog/fabricv4/#tag/Company-Profiles/operation/getCompanyProfile) |
| `list_company_profile_service_profiles` | Viewer | [Marketplace & Discovery] List all service profiles attached to an Equinix Fabric company profile. | [Get Service Profiles](https://docs.equinix.com/api-catalog/fabricv4/#tag/Company-Profiles/operation/getCompanyProfileServiceProfiles) |
| `search_company_profiles` | Viewer | [Marketplace & Discovery] Search for Equinix Fabric company profiles using advanced filtering, sorting, and pagination. | [Search Company Profiles](https://docs.equinix.com/api-catalog/fabricv4/#tag/Company-Profiles/operation/searchCompanyProfile) |

### Connections

| Tool | Level | Description | API Reference |
| ----- | ----- | ----- | ----- |
| `create_connection` | Operator | [Core Connectivity] Create a new Equinix Fabric connection between two access points. | [Create Connection](https://docs.equinix.com/api-catalog/fabricv4/#tag/Connections/operation/createConnection) |
| `operate_connection` | Operator | [Core Connectivity] Retry a connection operation (creation or deletion). | [Create Connection Action](https://docs.equinix.com/api-catalog/fabricv4/#tag/Connections/operation/createConnectionAction) |
| `search_connections` | Viewer | [Core Connectivity] Get a list of user's virtual connections using search criteria. | [Search Connections](https://docs.equinix.com/api-catalog/fabricv4/#tag/Connections/operation/searchConnections) |
| `update_connection` | Operator | [Core Connectivity] Update a connection using enum-based update type selection. | [Update Connection by ID](https://docs.equinix.com/api-catalog/fabricv4/#tag/Connections/operation/updateConnectionByUuid) |
| `validate_connection_request` | Viewer | [Core Connectivity] Before creating a connection, validate its payload and auth key. | [Validate Connection](https://docs.equinix.com/api-catalog/fabricv4/#tag/Connections/operation/validateConnections) |

### Device Links

| Tool | Level | Description | API Reference |
| ----- | ----- | ----- | ----- |
| `list_device_links` | Viewer | [Network Edge] List Network Edge device link groups. | [Get Device Links](https://docs.equinix.com/api-catalog/network-edgev1/#tag/Device-Link-Groups-and-Connections/operation/getDeviceLinkGroups) |

### Device Types

| Tool | Level | Description | API Reference |
| ----- | ----- | ----- | ----- |
| `list_allowed_interfaces` | Viewer | [Network Edge] Retrieve allowed interface configurations for a Network Edge device type and setup. | [List Allowed Interfaces](https://docs.equinix.com/api-catalog/network-edgev1/#tag/Availability-and-Metros/operation/getAllowedInterfaces) |
| `list_device_types` | Viewer | [Network Edge] Retrieve available Network Edge device types (Virtual Network Functions / VNFs). | [List Device Types](https://docs.equinix.com/api-catalog/network-edgev1/#tag/Availability-and-Metros/operation/getVirtualDeviceTypes) |

### Devices

| Tool | Level | Description | API Reference |
| ----- | ----- | ----- | ----- |
| `list_devices` | Viewer | [Network Edge] Retrieve all Network Edge virtual devices provisioned in the account. | [Get Virtual Devices](https://docs.equinix.com/api-catalog/network-edgev1/#tag/Virtual-Device/operation/getVirtualDevices) |

### Fabric Metros

| Tool | Level | Description | API Reference |
| ----- | ----- | ----- | ----- |
| `list_metros` | Viewer | [Marketplace & Discovery] | [List Available Metros](https://docs.equinix.com/api-catalog/fabricv4/#tag/Metros/operation/getMetros) |
| `list_ne_metros` | Viewer | [Network Edge] Retrieve Network Edge metros — optionally filtered to a single metro by code. | [List Available Metros](https://docs.equinix.com/api-catalog/network-edgev1/#tag/Availability-and-Metros/operation/getMetros) |

### Internet Access

| Tool | Level | Description | API Reference |
| ----- | ----- | ----- | ----- |
| `attach_ip_block_to_eia_service` | Operator | [Internet Access] Add one IP block route to an EIA Internet Access service. | [Update Internet Access Service by ID](https://docs.equinix.com/api-catalog/fabricv4/#tag/Internet-Access-Services/operation/patchEiaService) |
| `create_internet_access_fabric_port` | Operator | [Internet Access] Create an Equinix Internet Access Service (EIA) over a Fabric port. | [Create Internet Access Service](https://docs.equinix.com/api-catalog/fabricv4/#tag/Internet-Access-Services/operation/createEiaService) |
| `create_internet_access_network_edge` | Operator | [Internet Access] Create an Equinix Internet Access Service (EIA) from a Network Edge virtual device. | [Create Internet Access Service](https://docs.equinix.com/api-catalog/fabricv4/#tag/Internet-Access-Services/operation/createEiaService) |
| `search_internet_access` | Viewer | [Internet Access] Search for Equinix Internet Access Services (EIA) using advanced filtering, sorting, and pagination. | [Search Internet Access Services](https://docs.equinix.com/api-catalog/fabricv4/#tag/Internet-Access-Services/operation/searchEiaServices) |
| `update_internet_access_bandwidth` | Operator | [Internet Access] Update the bandwidth of an existing Equinix Internet Access Service (EIA). | [Update Internet Access Service by ID](https://docs.equinix.com/api-catalog/fabricv4/#tag/Internet-Access-Services/operation/patchEiaService) |

### Ip Blocks

| Tool | Level | Description | API Reference |
| ----- | ----- | ----- | ----- |
| `create_ip_block` | Operator | [Internet Access] Submit a new customer-owned (PI) or Equinix-assigned (PA) IP block request. | [Create IP Block](https://docs.equinix.com/api-catalog/fabricv4/#tag/IP-Blocks/operation/submitIpBlock) |
| `get_ip_block` | Viewer | [Internet Access] Retrieve a single IP block by UUID. | [Retrieve IP Block by ID](https://docs.equinix.com/api-catalog/fabricv4/#tag/IP-Blocks/operation/getIpBlock) |
| `search_ip_blocks` | Viewer | [Internet Access] Search IP blocks with filters, pagination, and sort. | [Search IP Blocks](https://docs.equinix.com/api-catalog/fabricv4/#tag/IP-Blocks/operation/searchIpBlocks) |

### Networks

| Tool | Level | Description | API Reference |
| ----- | ----- | ----- | ----- |
| `create_network` | Manager | [Core Connectivity] Create a new Equinix Fabric Network. | [Create Network](https://docs.equinix.com/api-catalog/fabricv4/#tag/Networks/operation/createNetwork) |
| `search_networks` | Viewer | [Core Connectivity] Search for Equinix Fabric Networks using advanced filtering, sorting, and pagination. | [Search Networks](https://docs.equinix.com/api-catalog/fabricv4/#tag/Networks/operation/searchNetworks) |
| `update_network` | Operator | [Core Connectivity] Update an Equinix Fabric Network attribute. | [Update Network By ID](https://docs.equinix.com/api-catalog/fabricv4/#tag/Networks/operation/updateNetworkByUuid) |

### Observability - Cloud Events

| Tool | Level | Description | API Reference |
| ----- | ----- | ----- | ----- |
| `search_cloud_events` | Viewer | [Observability] Search for Equinix Fabric cloud events using advanced filtering and pagination. | [Search Cloud Events](https://docs.equinix.com/api-catalog/fabricv4/#tag/Events/operation/searchCloudEvents) |

### Observability - Metrics

| Tool | Level | Description | API Reference |
| ----- | ----- | ----- | ----- |
| `list_metrics_by_metros` | Viewer | [Observability] Retrieve real-time metric details for all Equinix Fabric Metros. | [Get Metrics by Name](https://docs.equinix.com/api-catalog/fabricv4/#tag/Metrics/operation/getMetricByName) |
| `search_metrics` | Viewer | [Observability] Search for Equinix Fabric metrics using advanced filtering and pagination. | [Search Metrics](https://docs.equinix.com/api-catalog/fabricv4/#tag/Metrics/operation/searchMetrics) |

### Observability - Stream Alert Rules

| Tool | Level | Description | API Reference |
| ----- | ----- | ----- | ----- |
| `create_stream_alert_rule` | Operator | [Observability] Create a new alert rule for an Equinix Fabric Stream. | [Create Stream Alert Rule](https://docs.equinix.com/api-catalog/fabricv4/#tag/Stream-Alert-Rules/operation/createStreamAlertRules) |
| `get_stream_alert_rule` | Viewer | [Observability] Retrieve comprehensive details about a specific alert rule for an Equinix Fabric Stream. | [Get Stream Alert Rule](https://docs.equinix.com/api-catalog/fabricv4/#tag/Stream-Alert-Rules/operation/getStreamAlertRuleByUuid) |
| `list_stream_alert_rules` | Viewer | [Observability] Retrieve a list of all alert rules for a specific Equinix Fabric Stream. | [Get Stream Alert Rules](https://docs.equinix.com/api-catalog/fabricv4/#tag/Stream-Alert-Rules/operation/getStreamAlertRules) |
| `replace_stream_alert_rule` | Operator | [Observability] Replace an existing alert rule for an Equinix Fabric Stream. | [Update Stream Alert Rule](https://docs.equinix.com/api-catalog/fabricv4/#tag/Stream-Alert-Rules/operation/updateStreamAlertRuleByUuid) |

### Observability - Streams

| Tool | Level | Description | API Reference |
| ----- | ----- | ----- | ----- |
| `attach_stream_asset` | Operator | [Observability] Attach or re-attach an asset to a stream. | [Attach Asset](https://docs.equinix.com/api-catalog/fabricv4/#tag/Streams/operation/updateStreamAssetByUuid) |
| `create_stream` | Manager | [Observability] Creates a new Equinix Fabric Stream. | [Create Stream](https://docs.equinix.com/api-catalog/fabricv4/#tag/Streams/operation/createStreams) |
| `create_stream_subscription` | Operator | [Observability] | [Create Subscription](https://docs.equinix.com/api-catalog/fabricv4/#tag/Stream-Subscriptions/operation/createStreamSubscriptions) |
| `get_stream` | Viewer | [Observability] Retrieve comprehensive details about an Equinix Fabric Stream. | [Get Stream](https://docs.equinix.com/api-catalog/fabricv4/#tag/Streams/operation/getStreamByUuid) |
| `get_stream_attached_asset` | Viewer | [Observability] Retrieve comprehensive details about a specific attached asset for an Equinix Fabric Stream. | [Get Asset](https://docs.equinix.com/api-catalog/fabricv4/#tag/Streams/operation/getStreamAssetByUuid) |
| `get_stream_network_edge_device` | Viewer | [Observability] Retrieve details of a network edge device attached to an Equinix Fabric Stream. | [API Reference](https://docs.equinix.com/api-catalog/fabricv4/#tag/Streams/operation/getStreamNetworkEdgeDevices) |
| `get_stream_subscription` | Viewer | [Observability] | [Get Subscription](https://docs.equinix.com/api-catalog/fabricv4/#tag/Stream-Subscriptions/operation/getStreamSubscriptionByUuid) |
| `list_stream_attached_assets_by_type` | Viewer | [Observability] Retrieve a list of all attached assets with the specified type for a specific Equinix Fabric Stream. | [API Reference](https://docs.equinix.com/api-catalog/fabricv4/#tag/Streams/operation/getStreamAssets) |
| `list_stream_subscriptions` | Viewer | [Observability] | [Get Subscriptions](https://docs.equinix.com/api-catalog/fabricv4/#tag/Stream-Subscriptions/operation/getStreamSubscriptions) |
| `list_streams` | Viewer | [Observability] Fetch all streams available in Equinix Fabric. | [Get Streams](https://docs.equinix.com/api-catalog/fabricv4/#tag/Streams/operation/getStreams) |
| `search_attached_assets` | Viewer | [Observability] Get a list of user's stream attached assets using search criteria. | [Search Stream Assets](https://docs.equinix.com/api-catalog/fabricv4/#tag/Streams/operation/searchStreamAssets) |
| `search_stream_subscriptions` | Viewer | [Observability] Search Equinix Fabric stream subscriptions using advanced filters, nested OR clauses, sorting, and pagination. | [Search Stream Subscriptions](https://docs.equinix.com/api-catalog/fabricv4/#tag/Stream-Subscriptions/operation/searchStreamSubscriptions) |
| `search_streams` | Viewer | [Observability] Search Equinix Fabric streams using filters, wildcard matching, sorting, and pagination. | [Search Streams](https://docs.equinix.com/api-catalog/fabricv4/#tag/Streams/operation/searchStreams) |
| `update_stream` | Manager | [Observability] Update a stream using enum-based update type selection. | [Update Stream](https://docs.equinix.com/api-catalog/fabricv4/#tag/Streams/operation/updateStreamByUuid) |
| `update_stream_network_edge_device` | Operator | [Observability] Attach or replace a network edge device on an Equinix Fabric Stream. | [API Reference](https://docs.equinix.com/api-catalog/fabricv4/#tag/Streams/operation/updateStreamNetworkEdgeDevice) |
| `update_stream_subscription` | Operator | [Observability] | [Update Subscription](https://docs.equinix.com/api-catalog/fabricv4/#tag/Stream-Subscriptions/operation/updateStreamSubscriptionByUuid) |

### Ports

| Tool | Level | Description | API Reference |
| ----- | ----- | ----- | ----- |
| `attach_physical_ports_to_lag` | Operator | [Core Connectivity] Add one or more physical ports to an existing virtual LAG port. | [Add to Lag](https://docs.equinix.com/api-catalog/fabricv4/#tag/Ports/operation/addToLag) |
| `create_port` | Manager | [Core Connectivity] Create a new Equinix Fabric port (XF_PORT) via the Fabric API. | [Create Port](https://docs.equinix.com/api-catalog/fabricv4/#tag/Ports/operation/createPort) |
| `get_vlan_port` | Viewer | [Core Connectivity] Retrieve all VLANs (Link Protocols) associated with a specific Fabric port. | [Get Vlans](https://docs.equinix.com/api-catalog/fabricv4/#tag/Ports/operation/getVlans) |
| `search_ports` | Viewer | [Core Connectivity] Search for Equinix Fabric ports using advanced filtering, sorting, and pagination. | [Search Ports](https://docs.equinix.com/api-catalog/fabricv4/#tag/Ports/operation/searchPorts) |
| `update_port` | Operator | [Core Connectivity] Update a port using enum-based update type selection. | [Update Port by ID](https://docs.equinix.com/api-catalog/fabricv4/#tag/Ports/operation/updatePortByUuid) |

### Pricing

| Tool | Level | Description | API Reference |
| ----- | ----- | ----- | ----- |
| `get_ne_price` | Viewer | [Network Edge] Get the monthly price of a Network Edge (NE) virtual device before creating it. | [Calculate Price](https://docs.equinix.com/api-catalog/network-edgev1/#tag/Availability-and-Metros/operation/retrievePrice) |
| `search_prices` | Viewer | [Marketplace & Discovery] Search for Equinix Fabric product prices using structured, per-product-type filters. | [Search Prices](https://docs.equinix.com/api-catalog/fabricv4/#tag/Prices/operation/searchPrices) |

### Projects

| Tool | Level | Description | API Reference |
| ----- | ----- | ----- | ----- |
| `list_projects` | Viewer | Fetch all projects available in the Equinix Substrate Governance API. | [Get Projects](https://docs.equinix.com/api-catalog/getprojectsv2/#tag/Project/operation/getAllProjects) |

### Public Keys

| Tool | Level | Description | API Reference |
| ----- | ----- | ----- | ----- |
| `list_public_keys` | Viewer | [Network Edge] List the SSH public keys saved for Network Edge, so one can be used on a device. | [Get Public Keys](https://docs.equinix.com/api-catalog/network-edgev1/#tag/Availability-and-Metros/operation/getPublicKeys) |

### Route Aggregation Rules

| Tool | Level | Description | API Reference |
| ----- | ----- | ----- | ----- |
| `create_route_aggregation_rule` | Operator | [Cloud Routing & Policy] Create a new Equinix Route Aggregation Rule. | [Create Route Aggregation Rule](https://docs.equinix.com/api-catalog/fabricv4/#tag/Route-Aggregation-Rules/operation/createRouteAggregationRule) |
| `get_route_aggregation_rule` | Viewer | [Cloud Routing & Policy] Retrieve a specific Route Aggregation Rule under a specific Route Aggregation Policy. | [Get Route Aggregation Rule by ID](https://docs.equinix.com/api-catalog/fabricv4/#tag/Route-Aggregation-Rules/operation/getRouteAggregationRuleByUuid) |
| `get_route_aggregation_rule_change` | Viewer | [Cloud Routing & Policy] Retrieve a specific change or update log of an Equinix Route Aggregation Rule. | [Get Change By ID](https://docs.equinix.com/api-catalog/fabricv4/#tag/Route-Aggregation-Rules/operation/getRouteAggregationRuleChangeByUuid) |
| `list_route_aggregation_rule_changes` | Viewer | [Cloud Routing & Policy] Retrieve changes or update history of an Equinix Route Aggregation Rule. | [Get Route Aggregation Rule Changes](https://docs.equinix.com/api-catalog/fabricv4/#tag/Route-Aggregation-Rules/operation/getRouteAggregationRuleChanges) |
| `list_route_aggregation_rules` | Viewer | [Cloud Routing & Policy] Retrieve all Route Aggregation Rules under a specific Route Aggregation Policy. | [Get Route Aggregation Rules](https://docs.equinix.com/api-catalog/fabricv4/#tag/Route-Aggregation-Rules/operation/getRouteAggregationRules) |
| `update_route_aggregation_rule` | Operator | [Cloud Routing & Policy] Update a route aggregation rule using enum-based update type selection. | [Update Route Aggregation Rule](https://docs.equinix.com/api-catalog/fabricv4/#tag/Route-Aggregation-Rules/operation/patchRouteAggregationRuleByUuid) |

### Route Aggregations

| Tool | Level | Description | API Reference |
| ----- | ----- | ----- | ----- |
| `create_route_aggregation` | Operator | [Cloud Routing & Policy] Create a new Equinix Route Aggregation Policy. | [Create Route Aggregation](https://docs.equinix.com/api-catalog/fabricv4/#tag/Route-Aggregations/operation/createRouteAggregation) |
| `get_route_aggregation` | Viewer | [Cloud Routing & Policy] Retrieve details for a specific Route Aggregation Policy by UUID. | [Get Aggregation](https://docs.equinix.com/api-catalog/fabricv4/#tag/Route-Aggregations/operation/getRouteAggregationByUuid) |
| `get_route_aggregation_change` | Viewer | [Cloud Routing & Policy] Retrieve a specific change or update log of an Equinix Route Aggregation Policy. | [Get Change By ID](https://docs.equinix.com/api-catalog/fabricv4/#tag/Route-Aggregations/operation/getRouteAggregationChangeByUuid) |
| `list_route_aggregation_changes` | Viewer | [Cloud Routing & Policy] Retrieve changes or update history of an Equinix Route Aggregation Policy. | [Get Route Aggregation Changes](https://docs.equinix.com/api-catalog/fabricv4/#tag/Route-Aggregations/operation/getRouteAggregationChanges) |
| `list_route_aggregation_connections` | Viewer | [Cloud Routing & Policy] Retrieve all connections using a specific Route Aggregation Policy. | [Get Route Aggregation Connections](https://docs.equinix.com/api-catalog/fabricv4/#tag/Route-Aggregations/operation/getRouteAggregationConnections) |
| `search_route_aggregation_attachments_for_fcr` | Viewer | [Cloud Routing & Policy] Search for Equinix Route Aggregation Attachments using advanced filtering, sorting, and pagination. | [Search Cloud Router Route Aggregation Attachments](https://docs.equinix.com/api-catalog/fabricv4/#tag/Route-Aggregations/operation/searchCloudRouterRouteAggregationAttachments) |
| `search_route_aggregations` | Viewer | [Cloud Routing & Policy] Search for Equinix Route Aggregation Policies using advanced filtering, sorting, and pagination. | [Search Route Aggregations](https://docs.equinix.com/api-catalog/fabricv4/#tag/Route-Aggregations/operation/searchRouteAggregations) |
| `update_route_aggregation` | Operator | [Cloud Routing & Policy] Update a route aggregation using enum-based update type selection. | [Update Route Aggregation](https://docs.equinix.com/api-catalog/fabricv4/#tag/Route-Aggregations/operation/patchRouteAggregationByUuid) |

### Route Filter Rules

| Tool | Level | Description | API Reference |
| ----- | ----- | ----- | ----- |
| `create_route_filter_rule` | Operator | [Cloud Routing & Policy] Create a new Equinix Route Filter Rule. | [Create Route Filter Rule](https://docs.equinix.com/api-catalog/fabricv4/#tag/Route-Filter-Rules/operation/createRouteFilterRule) |
| `get_route_filter_rule` | Viewer | [Cloud Routing & Policy] Retrieve a specific Route Filter Rule under a specific Route Filter Policy. | [Get Route Filter Rule by ID](https://docs.equinix.com/api-catalog/fabricv4/#tag/Route-Filter-Rules/operation/getRouteFilterRuleByUuid) |
| `get_route_filter_rule_change` | Viewer | [Cloud Routing & Policy] Retrieve a specific change or update log of an Equinix Route Filter Rule. | [Get Change By ID](https://docs.equinix.com/api-catalog/fabricv4/#tag/Route-Filter-Rules/operation/getRouteFilterRuleChangeByUuid) |
| `list_route_filter_rule_changes` | Viewer | [Cloud Routing & Policy] Retrieve changes or update history of an Equinix Route Filter Rule. | [Get Route Filter Rule Changes](https://docs.equinix.com/api-catalog/fabricv4/#tag/Route-Filter-Rules/operation/getRouteFilterRuleChanges) |
| `list_route_filter_rules` | Viewer | [Cloud Routing & Policy] Retrieve all Route Filter Rules under a specific Route Filter Policy. | [Get Route Filter Rules](https://docs.equinix.com/api-catalog/fabricv4/#tag/Route-Filter-Rules/operation/getRouteFilterRules) |
| `update_route_filter_rule` | Operator | [Cloud Routing & Policy] Update a route filter rule using enum-based update type selection. | [Update Route Filter Rule](https://docs.equinix.com/api-catalog/fabricv4/#tag/Route-Filter-Rules/operation/patchRouteFilterRuleByUuid) |

### Route Filters

| Tool | Level | Description | API Reference |
| ----- | ----- | ----- | ----- |
| `create_route_filter` | Operator | [Cloud Routing & Policy] Create a new Equinix Route Filter Policy. | [Create Route Filter](https://docs.equinix.com/api-catalog/fabricv4/#tag/Route-Filters/operation/createRouteFilter) |
| `get_route_filter_change` | Viewer | [Cloud Routing & Policy] Retrieve a specific change or update log of an Equinix Route Filter Policy. | [Get Change By ID](https://docs.equinix.com/api-catalog/fabricv4/#tag/Route-Filters/operation/getRouteFilterChangeByUuid) |
| `list_route_filter_changes` | Viewer | [Cloud Routing & Policy] Retrieve changes or update history of an Equinix Route Filter Policy. | [Get Route Filter Changes](https://docs.equinix.com/api-catalog/fabricv4/#tag/Route-Filters/operation/getRouteFilterChanges) |
| `list_route_filter_connections` | Viewer | [Cloud Routing & Policy] Retrieve all connections using a specific Route Filter Policy. | [Get All Connections on Route Filter](https://docs.equinix.com/api-catalog/fabricv4/#tag/Route-Filters/operation/getRouteFilterConnections) |
| `search_route_filter_attachments_for_fcr` | Viewer | [Cloud Routing & Policy] Search for Equinix Route Filter Attachments using advanced filtering, sorting, and pagination. | [Search Cloud Router Route Filter Attachments](https://docs.equinix.com/api-catalog/fabricv4/#tag/Route-Filters/operation/searchCloudRouterRouteFilterAttachments) |
| `search_route_filters` | Viewer | [Cloud Routing & Policy] Search for Equinix Route Filter Policies using advanced filtering, sorting, and pagination. | [Search Route Filters](https://docs.equinix.com/api-catalog/fabricv4/#tag/Route-Filters/operation/searchRouteFilters) |
| `update_route_filter` | Operator | [Cloud Routing & Policy] Update a route filter using enum-based update type selection. | [Update Route Filter](https://docs.equinix.com/api-catalog/fabricv4/#tag/Route-Filters/operation/patchRouteFilterByUuid) |

### Routing Protocols

| Tool | Level | Description | API Reference |
| ----- | ----- | ----- | ----- |
| `attach_route_aggregation` | Operator | [Cloud Routing & Policy] Attach a Route Aggregation to a connection. | [Attach Aggregation](https://docs.equinix.com/api-catalog/fabricv4/#tag/Route-Aggregations/operation/attachConnectionRouteAggregation) |
| `attach_route_filter` | Operator | [Cloud Routing & Policy] Attach a Route Filter to a connection. | [Attach Route Filter](https://docs.equinix.com/api-catalog/fabricv4/#tag/Route-Filters/operation/attachConnectionRouteFilter) |
| `create_routing_protocol` | Operator | [Cloud Routing & Policy] Create a single Routing Protocol (DIRECT or BGP) for a connection. | [Create Routing Protocol](https://docs.equinix.com/api-catalog/fabricv4/#tag/Routing-Protocols/operation/createConnectionRoutingProtocol) |
| `create_routing_protocol_action` | Operator | [Cloud Routing & Policy] Create a BGP action on a routing protocol for a connection. | [Clear/Reset BGP](https://docs.equinix.com/api-catalog/fabricv4/#tag/Routing-Protocols/operation/postConnectionRoutingProtocolBgpActionByUuid) |
| `list_route_aggregations_for_connection` | Viewer | [Cloud Routing & Policy] Get all Route Aggregations attached to a connection, with optional filtering by UUID. | [Get Connection Route Aggregations](https://docs.equinix.com/api-catalog/fabricv4/#tag/Route-Aggregations/operation/getConnectionRouteAggregations) |
| `list_route_filters_for_connection` | Viewer | [Cloud Routing & Policy] Get all Route Filters attached to a connection, with optional filtering by UUID. | [Get Connection Route Filters](https://docs.equinix.com/api-catalog/fabricv4/#tag/Route-Filters/operation/getConnectionRouteFilters) |
| `list_routing_protocol_actions` | Viewer | [Cloud Routing & Policy] Get BGP actions for a routing protocol on a connection, optionally filtering by action UUID. | [Get BGP Actions](https://docs.equinix.com/api-catalog/fabricv4/#tag/Routing-Protocols/operation/getConnectionRoutingProtocolAllBgpActions) |
| `list_routing_protocols` | Viewer | [Cloud Routing & Policy] This tool fetches Routing Protocols for a specific connection. | [Get Routing Protocols](https://docs.equinix.com/api-catalog/fabricv4/#tag/Routing-Protocols/operation/getConnectionRoutingProtocols) |
| `replace_routing_protocol` | Operator | [Cloud Routing & Policy] Replace a Routing Protocol on a connection using PUT with a full payload. | [Replace Protocol](https://docs.equinix.com/api-catalog/fabricv4/#tag/Routing-Protocols/operation/replaceConnectionRoutingProtocolByUuid) |
| `update_routing_protocol` | Operator | [Cloud Routing & Policy] Update a Routing Protocol using JSON Patch operations. | [Patch Protocol](https://docs.equinix.com/api-catalog/fabricv4/#tag/Routing-Protocols/operation/patchConnectionRoutingProtocolByUuid) |

### Service Profiles

| Tool | Level | Description | API Reference |
| ----- | ----- | ----- | ----- |
| `create_service_profile` | Manager | [Marketplace & Discovery] Create a new Equinix Fabric Service Profile. | [Create Service Profile](https://docs.equinix.com/api-catalog/fabricv4/#tag/Service-Profiles/operation/createServiceProfile) |
| `list_service_profile_metros` | Viewer | [Marketplace & Discovery] Retrieve the list of metros where a specific service profile is available. | [Get Service Profile Metros](https://docs.equinix.com/api-catalog/fabricv4/#tag/Service-Profiles/operation/getServiceProfileMetrosByUuid) |
| `operate_service_profile_environment` | Viewer | Perform actions on a service profile environment, such as validating an activation key. | [Create Service Profile Environment Action](https://docs.equinix.com/api-catalog/fabricv4/#tag/Service-Profiles/operation/serviceProfileEnvironmentAction) |
| `replace_service_profile` | Operator | [Marketplace & Discovery] Replace an existing service profile with new configuration (PUT operation). | [Replace Service Profile](https://docs.equinix.com/api-catalog/fabricv4/#tag/Service-Profiles/operation/putServiceProfileByUuid) |
| `search_service_profiles` | Viewer | [Marketplace & Discovery] Search for Equinix Fabric service profiles using advanced filtering, sorting, and pagination. | [Search Service Profiles](https://docs.equinix.com/api-catalog/fabricv4/#tag/Service-Profiles/operation/searchServiceProfiles) |
| `update_service_profile` | Operator | [Marketplace & Discovery] Change the visibility of a service profile (PATCH operation). | [Update Service Profile](https://docs.equinix.com/api-catalog/fabricv4/#tag/Service-Profiles/operation/updateServiceProfileByUuid) |

### Service Tokens

| Tool | Level | Description | API Reference |
| ----- | ----- | ----- | ----- |
| `create_service_token` | Operator | [Core Connectivity] Create a new Equinix Fabric Service Token. | [Create Service Token](https://docs.equinix.com/api-catalog/fabricv4/#tag/Service-Tokens/operation/createServiceToken) |
| `search_service_tokens` | Viewer | [Core Connectivity] Search for Equinix Fabric Service Tokens using flexible filters. | [Search Service Tokens](https://docs.equinix.com/api-catalog/fabricv4/#tag/Service-Tokens/operation/searchServiceTokens) |
| `update_service_token` | Operator | [Core Connectivity] Update a service token property using a typed update request. | [Update Token By ID](https://docs.equinix.com/api-catalog/fabricv4/#tag/Service-Tokens/operation/updateServiceTokenByUuid) |
