# Objective: Extract structured data from unstructured input.

    Choose an unstructured text (e.g., "John Doe, age 29, lives in Paris and works as a software engineer.").

    Create a template prompt:

        "Extract the following fields from the text: Name, Age, Location, Occupation. Return the output in JSON format."

### unstructured text
The iPhone 15 Pro Max is priced at $1,099, released in September 2023, and produced by Apple.

### Template Prompt
Extract the following fields from the text: Product Name, Price, Release Date, Manufacturer. Return the output in JSON format.

   
```JSON
{
  "Product Name": "Galaxy S23 Ultra",
  "Price": "$1,199",
  "Release Date": "February 2023",
  "Manufacturer": "Samsung"
}
```

 ## Validate the output and ensure consistency across multiple inputs.

Check that:

All fields are extracted correctly → Product name, price, date, manufacturer.

JSON format is valid → Can be parsed automatically.

Prompt works on other products → Reusable across multiple inputs.