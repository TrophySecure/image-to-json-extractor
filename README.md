[Image To JSON Extractor](https://apify.com/apitale/image-to-json-extractor?fpr=data)

## Introduction

The "Image To Json Extractor" is an AI-powered Apify actor designed to automate the extraction of data from images and convert it into a structured JSON format. Leveraging advanced AI algorithms, this actor can intelligently analyze images, recognize text and text structures (e.g. tables), and transform this content into customizable JSON output. Developed to streamline data processing tasks, it eliminates manual data entry and enhances data accuracy and efficiency.

## Use Cases

This actor is incredibly versatile and can be used across various scenarios, including but not limited to:

- **Document Automation**: Automatically extract text from scanned documents, invoices, or receipts for easy data management and analysis.
- **Content Management**: Extract and structure data from images for content management systems, media platforms, enhancing SEO and content discoverability.
- **E-commerce & Retail**: Convert product page images into detailed JSON data for inventory management, product descriptions, and online catalogues.
- **Research and Development**: Facilitate data collection and analysis from scientific images, charts, and graphs for research purposes.
- **Making Content Accessible**: Help people who use screen readers by turning text in images into a format they can listen to.
- **Web Content Extraction**: Efficiently extract text from images across web apps, websites, social media, ads, and banners. Ideal for content analysis, monitoring, and archiving from various online sources.
- **Standardized Data Gathering**: Streamline data extraction from documents of similar types but different designs and formats. Ensures consistent data output for forms, reports, and more, facilitating easier integration and analysis.

## Input

The actor accepts the following inputs, allowing for flexible and tailored data extraction:

- **Image Source Type**: Specify the type of source provided in the image (e.g., invoice, receipt, website screenshot etc. ) to tailor the extraction process.
- **Source Text Language**: The ISO 639-3 language code of the source for accurate text recognition.
- **Extraction Data Schema**: Defines the schema for the data you wish to extract. Use our web tool for schema creation: [Schema Generator](https://data-structures-json-generator.apitale.click).
- **Image URL**: The publicly accessible URL of the source image to be processed.
- **OpenAI Service API Key**: Your [API key](https://platform.openai.com/api-keys) for accessing OpenAI's services.

Below is an example snapshot of the JSON input for the actor:

```
{
    "SourceType": "Invoice",
    "SourceLanguage": "ENG",
    "DataStructures": [
        {
            "Name": "customer",
            "Description": "Information about the customer",
            "Fields": [
                {
                    "Name": "customer_name",
                    "Description": "Name of the customer"
                },
                {
                    "Name": "customer_address",
                    "Description": "Address of the customer"
                }
            ]
        },
        {
            "Name": "invoice_item",
            "Description": "Details of each item in the invoice",
            "Fields": [
                {
                    "Name": "item_name",
                    "Description": "Name of the item"
                },
                {
                    "Name": "item_description",
                    "Description": "Description of the item"
                },
                {
                    "Name": "item_quantity",
                    "Description": "Quantity of the item"
                },
                {
                    "Name": "item_price",
                    "Description": "Price of the item in decimal format"
                }
            ]
        },
        {
            "Name": "invoice_summary",
            "Description": "Summary of the invoice",
            "Fields": [
                {
                    "Name": "total_amount",
                    "Description": "Total pay amount of the invoice"
                },
                {
                    "Name": "due_date",
                    "Description": "Due date of the invoice in YYYY-MM-DD format"
                },
                {
                    "Name": "currency",
                    "Description": "Currency of the invoice in ISO (3 letter format)"
                }
            ]
        }
    ],
    "SourceFileUrl": "https://*********/invoice-example.png",
    "OpenaiApiKey": "************"
}
```

## Output

Below is an example snapshot of the JSON output produced by the actor as a response to input example above:

```
{
  "customer": {
    "customer_name": "Bob Jones",
    "customer_address": "1901 W Madison Street, Chicago, IL 60612"
  },
  "invoice_item": [
    {
      "item_name": "Lawn Care - Standard Service",
      "item_description": "Standard lawn care and maintenance. Inspection, mow, and edge. Weekly service.",
      "item_quantity": 1,
      "item_price": 70.0
    },
    {
      "item_name": "Lawn Care - Silver Tier Addition",
      "item_description": "Add trim, weed removal, fertilizer (as needed), and inspection.",
      "item_quantity": 1,
      "item_price": 30.0
    },
    {
      "item_name": "Bush Trimming",
      "item_description": "Trimming of hedges on front of property.",
      "item_quantity": 1,
      "item_price": 25.0
    }
  ],
  "invoice_summary": {
    "total_amount": 131.25,
    "due_date": "2022-01-27",
    "currency": "USD"
  }
}
```

*please pay attention how output structure is controlled by input property `DataStructures`

## Limitations

While model used by is actor can be used in many situations, it is important to understand the limitations of it. Here are some of the limitations we are aware of:

- **Non-English**: The model may not perform optimally when handling images with text of non-Latin alphabets, such as Japanese or Korean.
- **Small text**: Enlarge text within the image to improve readability, but avoid cropping important details.
- **Rotation**: The model may misinterpret rotated / upside-down text or images.
- **Visual elements**: The model may struggle to understand graphs or text where colors or styles like solid, dashed, or dotted lines vary.
- **Spatial reasoning**: The model struggles with tasks requiring precise spatial localization, such as identifying chess positions.
- **Accuracy**: The model may generate incorrect descriptions or captions in certain scenarios.
- **Image shape**: The model struggles with panoramic and fisheye images.
- **Metadata** and resizing: The model doesn't process original file names or metadata, and images are resized before analysis, affecting their original dimensions.

For real-time examples and more detailed outputs, please refer to the Public run ID in the actor's Publication tab.

## Miscellaneous

The "Image To Json Extractor" actor is built with precision and intelligence, ensuring high-quality data extraction. For further guidance on how to use this actor and to explore its full capabilities, check out the following resources:

- [Apify Documentation](https://docs.apify.com/)
- [OpenAI API Documentation](https://openai.com/api/)

For any questions or assistance, feel free to reach out to our support team.