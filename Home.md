
![OpenAI Logo](https://mindfeederllc.com/mindfeeder2.png)


# Welcome to the Mindfeeder2 OpenAI Generator Wiki

This wiki provides information and guidance for using the Mindfeeder 2 OpenAI Generator project. The project is designed to generate new instruction, input, and output (IIO) pairs using OpenAI's GPT-3.5-turbo.

## Table of Contents

- [Getting Started](#getting-started)
- [Usage](#usage)
- [Input Data Format](#input-data-format)
- [Output Data Format](#output-data-format)
- [FAQ](#faq)

## Getting Started

Before you can use the OpenAI Generator, you'll need to meet the following requirements:

1. Python 3.6 or higher
2. `openai` Python package

To install the `openai` package, run the following command:

```bash
pip install openai
```

## Usage

Detailed usage instructions can be found in the project's README.md file.

### Input Data Format

The input data should be in JSON format, with each element containing an "instruction", "input", and "output" field. For example:


```
[
  {
    "instruction": "What is \"viewable CPM\" in relation to Display ads?",
    "input": "\"Viewable CPM\" refers to how much it costs for 1000 impressions of your ad. While many different bidding strategies are available for Display ads, it is important to remember that certain domains will command different rates for real estate on their sites. SEMrush found that the average rate was $2.80, so experimenting around that rate may be beneficial.",
    "output": "\"Viewable CPM\" refers to how much it costs for 1000 impressions of your ad."
  }
]
```

## Output Data Format

The generated data will be saved in the specified output file in JSON format, similar to the input data format.

## FAQ

#### How can I obtain an API key for OpenAI?

To obtain an API key, you will need to sign up for an OpenAI account. Visit the OpenAI API Pricing page for more information on available plans and pricing.

#### Can I use a different model other than GPT-3.5-turbo?

Yes, you can specify a different model using the --model command-line argument when running the generator script. However, the performance and results may vary depending on the model used. Currently ALL complete models are supported.

#### What is --max_workers and its recommended settings?

Depending on how quickly / acuritly you want the output from this scrip to be. You will set accordinly. Higher settings yeild quicker results. Lower setting yield higher quality results.

```--max_workers 12``` = Optimal Performance wirhout errors

```--max_workers 20``` = Optimal Speed & Performance wirhout errors

```--max_workers 30``` = Optimal Speed Performance with minimal errors

#### What is --max_workers and its recommended settings?

The key to this setting is to keep in mind the length of your responses from openai and they will stay under token length

```--num_instructions 5``` = Optimal Performance wirhout errors

#### What is --prompt_input and its recommended settings?

Used to inject a specified prompt right before the main insrruction to openai

```--prompt_input "Be as detailed as possible in your responses and use bullet points if needed to organize material."```