<div align="center">
  <img src="assets/pitinga.png" alt="pitinga logo" width="96" height="96" />

  <h1>pitinga</h1>
  <p><strong>Open-source tools for Azure DevOps, DevSecOps and Gradle</strong></p>
  <p>
    <a href="https://marketplace.visualstudio.com/publishers/pitinga">Visual Studio Marketplace</a>
    ·
    <a href="https://github.com/pitinga/azure-pipelines-tasks-vulnerability-reports/blob/main/docs/EXTENSIONS.md">Extension catalog</a>
  </p>
</div>

Independent open-source developer focused on build automation, software security and practical integrations. The projects below emphasize reliability, simplicity and native CLI compatibility.

## Azure Pipelines extensions

Five independent extensions with 18 pipeline tasks. Install only the tools your workflows need.

### Security & vulnerability management

| Extension | Purpose | Links |
| --- | --- | --- |
| **Trivy - Installer & Scanner** | Install Trivy and scan container images and other supported targets. | [Marketplace](https://marketplace.visualstudio.com/items?itemName=pitinga.azure-pipelines-tasks-trivy) · [Source](https://github.com/pitinga/azure-pipelines-tasks-trivy) |
| **Grype - Installer & Scanner** | Install verified Grype and Syft binaries and scan for vulnerabilities. | [Marketplace](https://marketplace.visualstudio.com/items?itemName=pitinga.azure-pipelines-tasks-grype) · [Source](https://github.com/pitinga/azure-pipelines-tasks-grype) |
| **Vulnerability Reports & Quality Gates** | Consolidate native JSON reports, deduplicate findings, generate reports and enforce fix-aware quality gates. | [Marketplace](https://marketplace.visualstudio.com/items?itemName=pitinga.pitinga-vulnerability-report-tasks) · [Source](https://github.com/pitinga/azure-pipelines-tasks-vulnerability-reports) |

Trivy and Grype can be used independently or together. Vulnerability Reports & Quality Gates accepts reports from either scanner or both, including reports generated directly by their CLIs.

### Source control & database management

| Extension | Purpose | Links |
| --- | --- | --- |
| **Azure Repos Git - Tasks** | Automate tags, branches, comparisons, changelogs and other Azure Repos Git operations. | [Marketplace](https://marketplace.visualstudio.com/items?itemName=pitinga.azure-pipelines-tasks-git) · [Source](https://github.com/pitinga/azure-pipelines-tasks-git) |
| **Database Migration Tasks for Flyway OSS** | Install Flyway OSS, execute database migrations and audit migration history. | [Marketplace](https://marketplace.visualstudio.com/items?itemName=pitinga.pitinga-database-migration-tasks) · [Source](https://github.com/pitinga/azure-pipelines-tasks-flyway) |

## Gradle plugins

| Plugin | Plugin ID | Documentation |
| --- | --- | --- |
| **Gradle Trivy Plugin** | `io.github.pitinga.trivy` | [Source & usage](https://github.com/pitinga/gradle-plugin-trivy) |
| **Gradle Grype Plugin** | `io.github.pitinga.grype` | [Source & usage](https://github.com/pitinga/gradle-plugin-grype) |

Integrate native vulnerability scanning into Gradle builds with configurable CLI options and report generation.

## Open-source development

- Independent, composable tools without mandatory companion extensions.
- English documentation, examples and task interfaces.
- Versioned releases and automated validation.

These are community-maintained projects, not official extensions from Microsoft, Aqua Security, Anchore or Flyway. See each repository for requirements, license, release availability and support.

[Browse all Marketplace extensions](https://marketplace.visualstudio.com/publishers/pitinga) · [Complete task catalog](https://github.com/pitinga/azure-pipelines-tasks-vulnerability-reports/blob/main/docs/EXTENSIONS.md)
