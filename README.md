<!--section="greenhouse_transformation_model"-->
# Greenhouse dbt Package

This dbt package transforms data from Fivetran's Greenhouse connector into analytics-ready tables.

## Resources

- Number of materialized models¹: 64
- Connector documentation
  - [Greenhouse connector documentation](https://fivetran.com/docs/connectors/applications/greenhouse)
  - [Greenhouse ERD](https://fivetran.com/docs/connectors/applications/greenhouse#schemainformation)
- dbt package documentation
  - [GitHub repository](https://github.com/fivetran/dbt_greenhouse)
  - [dbt Docs](https://fivetran.github.io/dbt_greenhouse/#!/overview)
  - [DAG](https://fivetran.github.io/dbt_greenhouse/#!/overview?g_v=1)
  - [Changelog](https://github.com/fivetran/dbt_greenhouse/blob/main/CHANGELOG.md)
- dbt Core™ supported versions
  - `>=1.10.0, <3.0.0`

## What does this dbt package do?
This package enables you to understand trends in sourcing, recruiting, interviewing, and hiring at your company. It creates enriched models with metrics focused on applications, interviews, and jobs.

### Output schema
Final output tables are generated in the following target schema:

```
<your_database>.<connector/schema_name>_greenhouse
```

### Final output tables

By default, this package materializes the following final tables:

| Table | Description |
| :---- | :---- |
| [greenhouse__application_enhanced](https://fivetran.github.io/dbt_greenhouse/#!/model/model.greenhouse.greenhouse__application_enhanced) | Tracks all candidate applications with complete applicant profiles including current pipeline stage, recruiter and coordinator assignments, contact information, resume links, and interview activity to manage the hiring funnel. <br></br>**Example Analytics Questions:**<ul><li>Which recruiters or sources generate the most applications and hires?</li><li>What is the average time from application to hire by job or candidate source?</li><li>How do application volumes and status distributions vary across different pipeline stages?</li></ul>|
| [greenhouse__job_enhanced](https://fivetran.github.io/dbt_greenhouse/#!/model/model.greenhouse.greenhouse__job_enhanced) | Provides comprehensive job posting data with metrics on application volumes, hiring outcomes, and team assignments to understand job performance and hiring effectiveness. <br></br>**Example Analytics Questions:**<ul><li>Which jobs have the most open applications and highest conversion rates to hire?</li><li>How long do job postings stay open before being filled?</li><li>What is the ratio of rejected to hired applications by department or office?</li></ul>|
| [greenhouse__interview_enhanced](https://fivetran.github.io/dbt_greenhouse/#!/model/model.greenhouse.greenhouse__interview_enhanced) | Tracks individual interviews between interviewers and candidates with feedback scores, interviewer information, and application status to evaluate interview effectiveness and candidate progression. <br></br>**Example Analytics Questions:**<ul><li>Which interviewers provide the most feedback and have the highest candidate advancement rates?</li><li>What is the distribution of interview recommendations by job or candidate source?</li><li>How do interview outcomes correlate with eventual hiring decisions?</li></ul>|
| [greenhouse__interview_scorecard_detail](https://fivetran.github.io/dbt_greenhouse/#!/model/model.greenhouse.greenhouse__interview_scorecard_detail) | Captures detailed interview scorecard ratings for each evaluation criterion to analyze interviewer feedback patterns and candidate assessment consistency. *Note: Does not include free-form text responses.* <br></br>**Example Analytics Questions:**<ul><li>Which scorecard attributes have the highest average ratings across all interviews?</li><li>How do scorecard ratings vary by interviewer or candidate source?</li><li>What rating patterns correlate with successful hires versus rejections?</li></ul>|
| [greenhouse__application_history](https://fivetran.github.io/dbt_greenhouse/#!/model/model.greenhouse.greenhouse__application_history) | Chronicles application progression through hiring stages with time-in-stage metrics, activity volumes, and recruiter assignments to analyze hiring velocity and pipeline bottlenecks. <br></br>**Example Analytics Questions:**<ul><li>What is the average time candidates spend in each hiring stage?</li><li>Which stages have the highest drop-off or rejection rates?</li><li>How does time-to-hire vary by job, department, or candidate source?</li></ul>|

¹ Each Quickstart transformation job run materializes these models if all components of this data model are enabled. This count includes all staging, intermediate, and final models materialized as `view`, `table`, or `incremental`.

---

## Prerequisites
To use this dbt package, you must have the following:

- At least one Fivetran Greenhouse connection syncing data into your destination.
- A **BigQuery**, **Snowflake**, **Redshift**, **PostgreSQL**, **Databricks**, or **DuckDB** destination, or a Fivetran **Managed Data Lake Service (MDLS)** destination with [Lake Compute](https://docs.getdbt.com/docs/lake-compute) enabled (requires dbt v2).

## How do I use the dbt package?
You can either add this dbt package in the Fivetran dashboard or import it into your dbt project:

- To add the package in the Fivetran dashboard, follow our [Quickstart guide](https://fivetran.com/docs/transformations/data-models/quickstart-management).
- To add the package to your dbt project, follow the setup instructions in the dbt package's [README file](https://github.com/fivetran/dbt_greenhouse/blob/main/README.md#how-do-i-use-the-dbt-package) to use this package.

<!--section-end-->

### Install the package
Include the following greenhouse package version in your `packages.yml` file:
> TIP: Check [dbt Hub](https://hub.getdbt.com/) for the latest installation instructions or [read the dbt docs](https://docs.getdbt.com/docs/package-management) for more information on installing packages.
```yaml
packages:
  - package: fivetran/greenhouse
    version: [">=1.8.0", "<1.9.0"]
```

### Define database and schema variables
#### Option A: Single connection
By default, this package runs using your destination and the `greenhouse` schema. If this is not where your Greenhouse data is (for example, if your Greenhouse schema is named `greenhouse_fivetran`), add the following configuration to your root `dbt_project.yml` file:

```yml
vars:
    greenhouse_database: your_destination_name
    greenhouse_schema: your_schema_name
```

#### Option B: Union multiple connections
If you have multiple Greenhouse connections in Fivetran and would like to use this package on all of them simultaneously, we have provided functionality to do so. For each source table, the package will union all of the data together and pass the unioned table into the transformations. The `source_relation` column in each model indicates the origin of each record.

To use this functionality, you will need to set the `greenhouse_sources` variable in your root `dbt_project.yml` file:

```yml
# dbt_project.yml

vars:
  greenhouse:
    greenhouse_sources:
      - database: connection_1_destination_name # Required
        schema: connection_1_schema_name # Required
        name: connection_1_source_name # Required only if following the step in the following subsection

      - database: connection_2_destination_name
        schema: connection_2_schema_name
        name: connection_2_source_name
```

#### Optional: Incorporate unioned sources into DAG

If you use [Fivetran Transformations for dbt Core™](https://fivetran.com/docs/transformations/dbt#transformationsfordbtcore) and are unioning multiple Greenhouse connections, you can define your sources in a property `.yml` file, [using this as a template](https://github.com/fivetran/dbt_greenhouse/blob/main/models/staging/src_greenhouse.yml). Set the variable `has_defined_sources: true` under the Greenhouse namespace in your `dbt_project.yml`. Otherwise, your Greenhouse connections won't appear in your DAG. See the `union_connections` macro [documentation](https://github.com/fivetran/dbt_fivetran_utils/tree/releases/v0.4.latest#optional-union-connections-defined-sources-configuration) for full configuration details.

### Disable models for non-existent sources
Your Greenhouse connection might not sync every table that this package expects. If your syncs exclude certain tables, it is because you either do not use that functionality in Greenhouse or have actively excluded some tables from your syncs.

To disable the corresponding functionality in the package, you must set the relevant config variables to `false`. By default, all variables are set to `true`. Alter variables only for the tables you want to disable:

```yml
vars:
    greenhouse_using_prospects: false # Disable if you do not use prospects and/or do not have the PROSPECT_POOL and PROSPECT_POOL_STAGE tables synced. Also removes prospect pool and stage data from the application_enhanced transform model
    greenhouse_using_eeoc: false # Disable if you do not have EEOC data synced and/or do not want to integrate it into the package models
    greenhouse_using_app_history: false # Disable if you do not have APPLICATION_HISTORY synced. This no longer controls greenhouse__application_history
    greenhouse_using_application_stage: false # Disable if you do not have APPLICATION_STAGE synced and/or do not want to run the application_history transform model
    greenhouse_using_job_office: false # Disable if you do not have JOB_OFFICE and/or OFFICE synced, or do not want to include offices in the job_enhanced transform model
    greenhouse_using_job_department: false # Disable if you do not have DEPARTMENT synced, or do not want to include departments in the job_enhanced transform model
    greenhouse_using_job_hiring_manager: false # Disable if you do not have JOB_HIRING_MANAGER synced, or do not want to include hiring manager data in the job_enhanced transform model
    greenhouse_using_job_owner: false # Disable if you do not have JOB_OWNER synced, or do not want to include recruiter/sourcer/coordinator data in the job_enhanced transform model
    greenhouse_using_job_post_location: false # Disable if you do not have JOB_POST_LOCATION synced, or do not want to include location data in the job_enhanced transform model
    greenhouse_using_interview: false # Disable if you do not have INTERVIEW synced. Disables the greenhouse__interview_enhanced and greenhouse__interview_scorecard_detail transform models, and removes interview data from the greenhouse__application_enhanced and greenhouse__job_enhanced transform models
    greenhouse_using_interviewer: false # Disable if you do not have INTERVIEWER synced. Disables the greenhouse__interview_scorecard_detail transform model and removes interviewer/scorecard data from the greenhouse__interview_enhanced and greenhouse__application_enhanced transform models
    greenhouse_using_note: false # Disable if you do not have NOTE synced, or do not want to include note data in the package models
    greenhouse_using_prospect_detail: false # Disable if you do not have PROSPECT_DETAIL synced, or do not want to include prospect owner data in the application_enhanced transform model
    greenhouse_using_job_candidate_attribute: false # Disable if you do not have JOB_CANDIDATE_ATTRIBUTE synced, or do not want to include attribute name/sort order data in the interview_scorecard_detail transform model
    greenhouse_using_scorecard_question: false # Disable if you do not have SCORECARD_QUESTION and SCORECARD_QUESTION_ANSWER synced, or do not want to include question text/answer data in the interview_scorecard_detail transform model
    greenhouse_using_interview_kit: false # Disable if you do not have INTERVIEW_KIT synced, or do not want to include interview kit duration/scheduling/anonymization data in the interview_enhanced transform model
    greenhouse_using_rejection_detail: false # Disable if you do not have REJECTION_DETAIL synced, or do not want to include rejection detail data in the application_enhanced transform model
    greenhouse_using_rejection_reason: false # Disable if you do not have REJECTION_REASON synced, or do not want to include rejection reason name/type data in the application_enhanced transform model
```
*Note: This package only integrates the above variables. If you'd like to disable other models, please create an [issue](https://github.com/fivetran/dbt_greenhouse/issues) specifying which ones.*

### (Optional) Additional configurations
<details open><summary>Expand/Collapse details</summary>

#### Passing Through Custom Columns
The Greenhouse `APPLICATION`, `JOB`, and `CANDIDATE` tables may have custom columns, all prefixed with `custom_field_`. To pass these columns along to the staging and final transformation models, add the following variables to your `dbt_project.yml` file:

```yml
vars:
    greenhouse_application_custom_columns: ['the', 'list', 'of', 'columns'] # these columns will be in the final application_enhanced model
    greenhouse_candidate_custom_columns: ['the', 'list', 'of', 'columns'] # these columns will be in the final application_enhanced model
    greenhouse_job_custom_columns: ['the', 'list', 'of', 'columns'] # these columns will be in the final job_enhanced model
```

#### Changing the Build Schema
By default this package will build the Greenhouse staging models within a schema titled (<target_schema> + `_stg_greenhouse`) and the Greenhouse final transform models within a schema titled (<target_schema> + `_greenhouse`) in your target database. If this is not where you would like you Greenhouse staging and final models to be written to, add the following configuration to your `dbt_project.yml` file:

```yml
models:
    greenhouse:
      +schema: my_new_schema_name # Leave +schema: blank to use the default target_schema.
      staging:
        +schema: my_new_schema_name # Leave +schema: blank to use the default target_schema.
```

#### Change the source table references
If an individual source table has a different name than the package expects, add the table name as it appears in your destination to the respective variable:

> IMPORTANT: See this project's [`dbt_project.yml`](https://github.com/fivetran/dbt_greenhouse/blob/main/dbt_project.yml) variable declarations to see the expected names.

```yml
vars:
    greenhouse_<default_source_table_name>_identifier: your_table_name 
```

#### Source casing for case-sensitive destinations
By default, the package applies case-insensitive comparisons when resolving `source_relation` values. If your destination is case-sensitive and you want downstream transformations to respect the exact casing of your source database and schema names, set the following variable:

```yml
vars:
    fivetran_using_source_casing: true
```
</details>

### (Optional) Orchestrate your models with Fivetran Transformations for dbt Core™
<details><summary>Expand for details</summary>
<br>

Fivetran offers the ability for you to orchestrate your dbt project through [Fivetran Transformations for dbt Core™](https://fivetran.com/docs/transformations/dbt#transformationsfordbtcore). Learn how to set up your project for orchestration through Fivetran in our [Transformations for dbt Core setup guides](https://fivetran.com/docs/transformations/dbt/setup-guide#transformationsfordbtcoresetupguide).
</details>

## Does this package have dependencies?
This dbt package is dependent on the following dbt packages. These dependencies are installed by default within this package. For more information on the following packages, refer to the [dbt hub](https://hub.getdbt.com/) site.
> IMPORTANT: If you have any of these dependent packages in your own `packages.yml` file, we highly recommend that you remove them from your root `packages.yml` to avoid package version conflicts.

```yml
packages:
    - package: fivetran/fivetran_utils
      version: [">=0.4.0", "<0.5.0"]

    - package: dbt-labs/dbt_utils
      version: [">=1.0.0", "<2.0.0"]
```

<!--section="greenhouse_maintenance"-->
## How is this package maintained and can I contribute?

### Package Maintenance
The Fivetran team maintaining this package only maintains the [latest version](https://hub.getdbt.com/fivetran/greenhouse/latest/) of the package. We highly recommend you stay consistent with the latest version of the package and refer to the [CHANGELOG](https://github.com/fivetran/dbt_greenhouse/blob/main/CHANGELOG.md) and release notes for more information on changes across versions.

### Contributions
A small team of analytics engineers at Fivetran develops these dbt packages. However, the packages are made better by community contributions.

We highly encourage and welcome contributions to this package. Learn how to contribute to a package by reading the guidelines in our [CONTRIBUTING.md](https://github.com/fivetran/dbt_greenhouse/blob/main/CONTRIBUTING.md) document.

<!--section-end-->

## Are there any resources available?
- If you have questions or want to reach out for help, see the [GitHub Issue](https://github.com/fivetran/dbt_greenhouse/issues/new/choose) section to find the right avenue of support for you.
- If you would like to provide feedback to the dbt package team at Fivetran or would like to request a new dbt package, fill out our [Feedback Form](https://www.surveymonkey.com/r/DQ7K7WW).