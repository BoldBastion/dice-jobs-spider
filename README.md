[Dice Jobs Spider](https://apify.com/getdataforme/dice-jobs-spider?fpr=data)

## Introduction

The Dice Jobs Spider is a powerful Apify Actor designed to scrape job listings from Dice.com, one of the leading job search platforms. It efficiently extracts detailed job data, including titles, companies, locations, salaries, and descriptions, enabling users to gather comprehensive employment information for analysis or integration into other systems. This tool is ideal for HR professionals, recruiters, and data analysts seeking automated, reliable job market insights.

## Features

- **Comprehensive Data Extraction**: Captures key job details such as title, company, location, salary range, job type, and full descriptions from Dice.com listings.
- **Flexible URL Input**: Supports multiple starting URLs, allowing targeted scraping of specific job categories or search results.
- **High Reliability**: Built with robust error handling and anti-detection measures to ensure consistent performance and avoid blocks.
- **Scalable Performance**: Optimized for handling large volumes of job data with efficient crawling and minimal resource usage.
- **Structured Output**: Delivers clean, JSON-formatted data ready for export to CSV, Excel, or databases.
- **Customizable Filtering**: Easily configurable to focus on specific job types, locations, or keywords.
- **Real-Time Monitoring**: Provides live logs and progress tracking during runs for transparency and debugging.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| Urls | array | No | An array of URLs to start scraping from. Each URL should point to a Dice.com jobs page or search result. Must include at least one valid HTTP/HTTPS URL. | ["[https://www.dice.com/jobs/q-IT+Support-jobs](https://www.dice.com/jobs/q-IT+Support-jobs)", "[https://www.dice.com/jobs/q-software-engineer-jobs](https://www.dice.com/jobs/q-software-engineer-jobs)"] |

## Example Usage

### Input Configuration

```
{
  "Urls": [
    "https://www.dice.com/jobs/q-IT+Support-jobs"
  ]
}
```

### Example Output

```
[
  {
    "jobTitle": "IT Support Specialist",
    "company": "TechCorp Inc.",
    "location": "New York, NY",
    "salary": "$50,000 - $70,000",
    "jobType": "Full-time",
    "description": "Provide technical support for IT systems...",
    "postedDate": "2023-10-01",
    "url": "https://www.dice.com/job-detail/..."
  }
]
```

## Use Cases

- **Market Research and Analysis**: Analyze job trends, salary ranges, and demand for specific skills in the tech industry.
- **Competitive Intelligence**: Monitor competitors' hiring patterns and job postings to inform recruitment strategies.
- **Price Monitoring**: Track salary data for roles to benchmark compensation packages.
- **Content Aggregation**: Collect and aggregate job listings for publishing on job boards or newsletters.
- **Academic Research**: Gather data for studies on employment markets, diversity in hiring, or career development.
- **Business Automation**: Integrate job data into HR systems for automated candidate sourcing or reporting.

## Installation and Usage

1. Search for "Dice Jobs Spider" in the Apify Store
2. Click "Try for free" or "Run"
3. Configure input parameters
4. Click "Start" to begin extraction
5. Monitor progress in the log
6. Export results in your preferred format (JSON, CSV, Excel)

## Output Format

The Actor outputs data in JSON format, with each job represented as an object containing fields like `jobTitle`, `company`, `location`, `salary`, `jobType`, `description`, `postedDate`, and `url`. This structure ensures easy parsing and integration into databases or analysis tools. The output is an array of these objects, allowing for batch processing of multiple jobs.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!