# Poverty-Probability-Mapping
A comprehensive geospatial analysis system that estimates poverty likelihood across grid cells using machine learning and remote sensing proxies. This project directly supports SDG 1 (No Poverty) by identifying high-risk areas and providing actionable insights for targeted interventions.
The system leverages multiple data sources including satellite imagery, infrastructure data, and demographic indicators to create detailed poverty probability maps that can guide policy decisions and resource allocation.
🎯 Project Objectives

Primary Goal: Map poverty probability across geographic regions to support SDG 1 implementation
Secondary Goals:

Identify high-risk communities needing immediate intervention
Analyze correlation between infrastructure and poverty indicators
Provide data-driven recommendations for poverty reduction programs
Enable evidence-based policy making for sustainable development



🔬 Methodology
Data Sources

Night-time Lights: VIIRS satellite data proxy for economic activity
Road Infrastructure: OpenStreetMap (OSM) road network analysis
Housing Quality: Roof material assessment from census data
Telecommunications: Mobile network activity and coverage
Demographics: Population density and settlement patterns
Geographic: Distance to urban centers and accessibility metrics

AI/ML Techniques

Gradient Boosting Regression: Primary poverty prediction model
XGBoost: Alternative ensemble method for comparison
Spatial Regression: Geographic correlation analysis
Feature Engineering: Multi-source data integration and weighting

Model Features
pythonFeatures Used:
├── night_lights          # Economic activity proxy (0-1)
├── road_access           # Infrastructure connectivity (0-1)
├── roof_quality          # Housing quality indicator (0-1)
├── mobile_activity       # Telecom coverage proxy (0-1)
├── population_density    # Settlement density
└── distance_to_urban     # Geographic isolation metric
