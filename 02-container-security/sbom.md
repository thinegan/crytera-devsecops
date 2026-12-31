### Software Bill of Materials (SBOM)

![SBOM](../diagrams/sbom-dashboard.png)

Software Bill of Materials (SBOM) provides visibility into the software components, packages, libraries, and dependencies included in container images.

The SBOM scanning service provides centralized inventory and vulnerability visibility across container images stored in the Nexus Docker registry.

#### Architecture

The SBOM security pipeline uses the following components:

| Component | Purpose |
|---|---|
| Syft | Generates CycloneDX SBOM documents from container images. |
| Grype | Scans SBOM documents for known vulnerabilities. |
| Nexus Repository | Stores generated SBOM and vulnerability scan reports. |
| Datadog | Collects vulnerability findings, scan summaries, and pipeline events. |
| Codefresh | Automates the SBOM generation and vulnerability scanning workflow. |

#### Scanning Workflow

The pipeline performs the following operations:

1. **Image Discovery** – Discovers the latest matching container images from the Nexus Docker repository.
2. **SBOM Generation** – Uses Syft to inspect each container image and generate a CycloneDX JSON SBOM.
3. **Vulnerability Scanning** – Uses Grype to scan the generated SBOM for known vulnerabilities. The pipeline uses `--only-fixed` to focus on vulnerabilities with available fixes.
4. **Finding Collection** – Extracts vulnerability information, including vulnerability identifiers, severity, affected packages, installed versions, and available fixed versions.
5. **Artifact Storage** – Uploads the CycloneDX SBOM and Grype JSON reports to the Nexus SBOM repository.
6. **Security Monitoring** – Sends individual vulnerability findings and per-image scan summaries to Datadog.

#### SBOM Artifact Storage

Generated artifacts are retained in the Nexus `sboms-hosted` repository.

The storage structure is organized by image name and image tag:

```text
sboms-hosted/
└── <image-name>/
    └── <image-tag>/
        ├── <image>_<timestamp>.cdx.json
        └── <image>_<timestamp>.grype.json
```

- `.cdx.json` – CycloneDX SBOM containing the inventory of components identified in the container image.
- `.grype.json` – Grype vulnerability scan results.

This provides traceability between a container image version, its software inventory, and its vulnerability assessment.

#### Vulnerability Monitoring

Datadog receives structured events from the SBOM pipeline.

The main event types include:

| Event Type | Description |
|---|---|
| `sbom_pipeline` | Pipeline execution lifecycle and overall result. |
| `sbom_discovery` | Number of container images discovered. |
| `sbom_image_scan` | Individual image scan activity. |
| `sbom_vulnerability` | Individual package-level vulnerability findings. |
| `sbom_vulnerability_clear` | Confirms that an image scan detected zero vulnerabilities. |
| `sbom_image_summary` | Per-image scan status, artifact upload status, and vulnerability counts. |

The Datadog dashboards provide visibility into:

- Vulnerability severity distribution.
- Affected packages and installed versions.
- Available fixed versions.
- Image-level vulnerability summaries.
- Clean image scans and all-clear events.
- Historical scan results and pipeline execution status.

#### Security Benefits

The SBOM implementation provides:

- **Software Inventory:** Visibility into packages and dependencies included in container images.
- **Vulnerability Detection:** Identification of known vulnerabilities in installed components.
- **Remediation Visibility:** Identification of available fixed versions for affected packages.
- **Image Traceability:** Association of SBOM and vulnerability reports with specific image tags.
- **Auditability:** Retention of SBOM and vulnerability reports in Nexus.
- **Continuous Monitoring:** Centralized reporting and security visibility through Datadog.

The SBOM scanning service operates independently of individual application deployment pipelines and provides centralized scanning across the container images maintained in Nexus.