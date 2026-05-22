# PROJECT---4
AB_TESTING 
[ab_testing_project4_.ipynb](https://github.com/user-attachments/files/28134650/ab_testing_project4_.ipynb)
{
  "nbformat": 4,
  "nbformat_minor": 5,
  "metadata": {
    "kernelspec": {
      "display_name": "Python 3",
      "language": "python",
      "name": "python3"
    },
    "language_info": {
      "name": "python",
      "version": "3.10.0"
    },
    "colab": {
      "provenance": []
    }
  },
  "cells": [
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "id": "96AenFJMDJGJ",
        "outputId": "b027a459-f408-4622-8b30-001d94a09d73"
      },
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "all libraries imported successfully\n"
          ]
        }
      ],
      "source": [
        "import pandas as pd\n",
        "import numpy as np\n",
        "from scipy import stats\n",
        "from scipy.stats import t as t_dist\n",
        "import matplotlib.pyplot as plt\n",
        "import seaborn as sns\n",
        "import warnings\n",
        "warnings.filterwarnings('ignore')\n",
        "\n",
        "print('all libraries imported successfully')"
      ],
      "id": "96AenFJMDJGJ"
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "id": "b5DbDnmbDJGQ",
        "outputId": "9f464db1-0d3e-4ed9-d8ab-2a7c8cd92292"
      },
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "dataset created\n",
            "total rows: 9460\n"
          ]
        }
      ],
      "source": [
        "np.random.seed(42)\n",
        "\n",
        "n1 = 4720\n",
        "n2 = 4740\n",
        "\n",
        "# making control group data\n",
        "control = pd.DataFrame({\n",
        "    'user_id'    : range(1, n1+1),\n",
        "    'variant'    : 'Control',\n",
        "    'conversion' : np.random.binomial(1, 0.1201, n1),\n",
        "    'revenue'    : np.where(np.random.binomial(1, 0.1201, n1),\n",
        "                            np.random.normal(35.2, 12.4, n1).clip(5), 0.0),\n",
        "    'timestamp'  : pd.date_range('2024-01-01', periods=n1, freq='3min')\n",
        "})\n",
        "\n",
        "# making treatment group data\n",
        "treatment = pd.DataFrame({\n",
        "    'user_id'    : range(n1+1, n1+n2+1),\n",
        "    'variant'    : 'Treatment',\n",
        "    'conversion' : np.random.binomial(1, 0.1285, n2),\n",
        "    'revenue'    : np.where(np.random.binomial(1, 0.1285, n2),\n",
        "                            np.random.normal(38.7, 13.1, n2).clip(5), 0.0),\n",
        "    'timestamp'  : pd.date_range('2024-01-01', periods=n2, freq='3min')\n",
        "})\n",
        "\n",
        "# combining both groups\n",
        "df = pd.concat([control, treatment], ignore_index=True)\n",
        "print('dataset created')\n",
        "print('total rows:', len(df))"
      ],
      "id": "b5DbDnmbDJGQ"
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/",
          "height": 206
        },
        "id": "Y21SOwm5DJGR",
        "outputId": "7906f369-06f3-4373-e6e0-9865fe13176d"
      },
      "outputs": [
        {
          "output_type": "execute_result",
          "data": {
            "text/plain": [
              "   user_id  variant  conversion  revenue           timestamp\n",
              "0        1  Control           0      0.0 2024-01-01 00:00:00\n",
              "1        2  Control           1      0.0 2024-01-01 00:03:00\n",
              "2        3  Control           0      0.0 2024-01-01 00:06:00\n",
              "3        4  Control           0      0.0 2024-01-01 00:09:00\n",
              "4        5  Control           0      0.0 2024-01-01 00:12:00"
            ],
            "text/html": [
              "\n",
              "  <div id=\"df-2b067124-7346-4c3c-95a2-f3f856c71011\" class=\"colab-df-container\">\n",
              "    <div>\n",
              "<style scoped>\n",
              "    .dataframe tbody tr th:only-of-type {\n",
              "        vertical-align: middle;\n",
              "    }\n",
              "\n",
              "    .dataframe tbody tr th {\n",
              "        vertical-align: top;\n",
              "    }\n",
              "\n",
              "    .dataframe thead th {\n",
              "        text-align: right;\n",
              "    }\n",
              "</style>\n",
              "<table border=\"1\" class=\"dataframe\">\n",
              "  <thead>\n",
              "    <tr style=\"text-align: right;\">\n",
              "      <th></th>\n",
              "      <th>user_id</th>\n",
              "      <th>variant</th>\n",
              "      <th>conversion</th>\n",
              "      <th>revenue</th>\n",
              "      <th>timestamp</th>\n",
              "    </tr>\n",
              "  </thead>\n",
              "  <tbody>\n",
              "    <tr>\n",
              "      <th>0</th>\n",
              "      <td>1</td>\n",
              "      <td>Control</td>\n",
              "      <td>0</td>\n",
              "      <td>0.0</td>\n",
              "      <td>2024-01-01 00:00:00</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>1</th>\n",
              "      <td>2</td>\n",
              "      <td>Control</td>\n",
              "      <td>1</td>\n",
              "      <td>0.0</td>\n",
              "      <td>2024-01-01 00:03:00</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>2</th>\n",
              "      <td>3</td>\n",
              "      <td>Control</td>\n",
              "      <td>0</td>\n",
              "      <td>0.0</td>\n",
              "      <td>2024-01-01 00:06:00</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>3</th>\n",
              "      <td>4</td>\n",
              "      <td>Control</td>\n",
              "      <td>0</td>\n",
              "      <td>0.0</td>\n",
              "      <td>2024-01-01 00:09:00</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>4</th>\n",
              "      <td>5</td>\n",
              "      <td>Control</td>\n",
              "      <td>0</td>\n",
              "      <td>0.0</td>\n",
              "      <td>2024-01-01 00:12:00</td>\n",
              "    </tr>\n",
              "  </tbody>\n",
              "</table>\n",
              "</div>\n",
              "    <div class=\"colab-df-buttons\">\n",
              "\n",
              "  <div class=\"colab-df-container\">\n",
              "    <button class=\"colab-df-convert\" onclick=\"convertToInteractive('df-2b067124-7346-4c3c-95a2-f3f856c71011')\"\n",
              "            title=\"Convert this dataframe to an interactive table.\"\n",
              "            style=\"display:none;\">\n",
              "\n",
              "  <svg xmlns=\"http://www.w3.org/2000/svg\" height=\"24px\" viewBox=\"0 -960 960 960\">\n",
              "    <path d=\"M120-120v-720h720v720H120Zm60-500h600v-160H180v160Zm220 220h160v-160H400v160Zm0 220h160v-160H400v160ZM180-400h160v-160H180v160Zm440 0h160v-160H620v160ZM180-180h160v-160H180v160Zm440 0h160v-160H620v160Z\"/>\n",
              "  </svg>\n",
              "    </button>\n",
              "\n",
              "  <style>\n",
              "    .colab-df-container {\n",
              "      display:flex;\n",
              "      gap: 12px;\n",
              "    }\n",
              "\n",
              "    .colab-df-convert {\n",
              "      background-color: #E8F0FE;\n",
              "      border: none;\n",
              "      border-radius: 50%;\n",
              "      cursor: pointer;\n",
              "      display: none;\n",
              "      fill: #1967D2;\n",
              "      height: 32px;\n",
              "      padding: 0 0 0 0;\n",
              "      width: 32px;\n",
              "    }\n",
              "\n",
              "    .colab-df-convert:hover {\n",
              "      background-color: #E2EBFA;\n",
              "      box-shadow: 0px 1px 2px rgba(60, 64, 67, 0.3), 0px 1px 3px 1px rgba(60, 64, 67, 0.15);\n",
              "      fill: #174EA6;\n",
              "    }\n",
              "\n",
              "    .colab-df-buttons div {\n",
              "      margin-bottom: 4px;\n",
              "    }\n",
              "\n",
              "    [theme=dark] .colab-df-convert {\n",
              "      background-color: #3B4455;\n",
              "      fill: #D2E3FC;\n",
              "    }\n",
              "\n",
              "    [theme=dark] .colab-df-convert:hover {\n",
              "      background-color: #434B5C;\n",
              "      box-shadow: 0px 1px 3px 1px rgba(0, 0, 0, 0.15);\n",
              "      filter: drop-shadow(0px 1px 2px rgba(0, 0, 0, 0.3));\n",
              "      fill: #FFFFFF;\n",
              "    }\n",
              "  </style>\n",
              "\n",
              "    <script>\n",
              "      const buttonEl =\n",
              "        document.querySelector('#df-2b067124-7346-4c3c-95a2-f3f856c71011 button.colab-df-convert');\n",
              "      buttonEl.style.display =\n",
              "        google.colab.kernel.accessAllowed ? 'block' : 'none';\n",
              "\n",
              "      async function convertToInteractive(key) {\n",
              "        const element = document.querySelector('#df-2b067124-7346-4c3c-95a2-f3f856c71011');\n",
              "        const dataTable =\n",
              "          await google.colab.kernel.invokeFunction('convertToInteractive',\n",
              "                                                    [key], {});\n",
              "        if (!dataTable) return;\n",
              "\n",
              "        const docLinkHtml = 'Like what you see? Visit the ' +\n",
              "          '<a target=\"_blank\" href=https://colab.research.google.com/notebooks/data_table.ipynb>data table notebook</a>'\n",
              "          + ' to learn more about interactive tables.';\n",
              "        element.innerHTML = '';\n",
              "        dataTable['output_type'] = 'display_data';\n",
              "        await google.colab.output.renderOutput(dataTable, element);\n",
              "        const docLink = document.createElement('div');\n",
              "        docLink.innerHTML = docLinkHtml;\n",
              "        element.appendChild(docLink);\n",
              "      }\n",
              "    </script>\n",
              "  </div>\n",
              "\n",
              "\n",
              "    </div>\n",
              "  </div>\n"
            ],
            "application/vnd.google.colaboratory.intrinsic+json": {
              "type": "dataframe",
              "variable_name": "df",
              "summary": "{\n  \"name\": \"df\",\n  \"rows\": 9460,\n  \"fields\": [\n    {\n      \"column\": \"user_id\",\n      \"properties\": {\n        \"dtype\": \"number\",\n        \"std\": 2731,\n        \"min\": 1,\n        \"max\": 9460,\n        \"num_unique_values\": 9460,\n        \"samples\": [\n          6401,\n          8202,\n          4766\n        ],\n        \"semantic_type\": \"\",\n        \"description\": \"\"\n      }\n    },\n    {\n      \"column\": \"variant\",\n      \"properties\": {\n        \"dtype\": \"category\",\n        \"num_unique_values\": 2,\n        \"samples\": [\n          \"Treatment\",\n          \"Control\"\n        ],\n        \"semantic_type\": \"\",\n        \"description\": \"\"\n      }\n    },\n    {\n      \"column\": \"conversion\",\n      \"properties\": {\n        \"dtype\": \"number\",\n        \"std\": 0,\n        \"min\": 0,\n        \"max\": 1,\n        \"num_unique_values\": 2,\n        \"samples\": [\n          1,\n          0\n        ],\n        \"semantic_type\": \"\",\n        \"description\": \"\"\n      }\n    },\n    {\n      \"column\": \"revenue\",\n      \"properties\": {\n        \"dtype\": \"number\",\n        \"std\": 13.144331616992131,\n        \"min\": 0.0,\n        \"max\": 79.79058723302177,\n        \"num_unique_values\": 1171,\n        \"samples\": [\n          34.42307762848782,\n          24.83520883033301\n        ],\n        \"semantic_type\": \"\",\n        \"description\": \"\"\n      }\n    },\n    {\n      \"column\": \"timestamp\",\n      \"properties\": {\n        \"dtype\": \"date\",\n        \"min\": \"2024-01-01 00:00:00\",\n        \"max\": \"2024-01-10 20:57:00\",\n        \"num_unique_values\": 4740,\n        \"samples\": [\n          \"2024-01-05 19:39:00\",\n          \"2024-01-01 17:42:00\"\n        ],\n        \"semantic_type\": \"\",\n        \"description\": \"\"\n      }\n    }\n  ]\n}"
            }
          },
          "metadata": {},
          "execution_count": 3
        }
      ],
      "source": [
        "# checking first few rows\n",
        "df.head()"
      ],
      "id": "Y21SOwm5DJGR"
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/",
          "height": 206
        },
        "id": "9hM7Rkf8DJGS",
        "outputId": "7a953542-61b5-4559-f758-6f70e76dab21"
      },
      "outputs": [
        {
          "output_type": "execute_result",
          "data": {
            "text/plain": [
              "      user_id    variant  conversion  revenue           timestamp\n",
              "9455     9456  Treatment           0      0.0 2024-01-10 20:45:00\n",
              "9456     9457  Treatment           0      0.0 2024-01-10 20:48:00\n",
              "9457     9458  Treatment           0      0.0 2024-01-10 20:51:00\n",
              "9458     9459  Treatment           0      0.0 2024-01-10 20:54:00\n",
              "9459     9460  Treatment           0      0.0 2024-01-10 20:57:00"
            ],
            "text/html": [
              "\n",
              "  <div id=\"df-46677fcc-c01b-4e5e-8270-537ed6237f46\" class=\"colab-df-container\">\n",
              "    <div>\n",
              "<style scoped>\n",
              "    .dataframe tbody tr th:only-of-type {\n",
              "        vertical-align: middle;\n",
              "    }\n",
              "\n",
              "    .dataframe tbody tr th {\n",
              "        vertical-align: top;\n",
              "    }\n",
              "\n",
              "    .dataframe thead th {\n",
              "        text-align: right;\n",
              "    }\n",
              "</style>\n",
              "<table border=\"1\" class=\"dataframe\">\n",
              "  <thead>\n",
              "    <tr style=\"text-align: right;\">\n",
              "      <th></th>\n",
              "      <th>user_id</th>\n",
              "      <th>variant</th>\n",
              "      <th>conversion</th>\n",
              "      <th>revenue</th>\n",
              "      <th>timestamp</th>\n",
              "    </tr>\n",
              "  </thead>\n",
              "  <tbody>\n",
              "    <tr>\n",
              "      <th>9455</th>\n",
              "      <td>9456</td>\n",
              "      <td>Treatment</td>\n",
              "      <td>0</td>\n",
              "      <td>0.0</td>\n",
              "      <td>2024-01-10 20:45:00</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>9456</th>\n",
              "      <td>9457</td>\n",
              "      <td>Treatment</td>\n",
              "      <td>0</td>\n",
              "      <td>0.0</td>\n",
              "      <td>2024-01-10 20:48:00</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>9457</th>\n",
              "      <td>9458</td>\n",
              "      <td>Treatment</td>\n",
              "      <td>0</td>\n",
              "      <td>0.0</td>\n",
              "      <td>2024-01-10 20:51:00</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>9458</th>\n",
              "      <td>9459</td>\n",
              "      <td>Treatment</td>\n",
              "      <td>0</td>\n",
              "      <td>0.0</td>\n",
              "      <td>2024-01-10 20:54:00</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>9459</th>\n",
              "      <td>9460</td>\n",
              "      <td>Treatment</td>\n",
              "      <td>0</td>\n",
              "      <td>0.0</td>\n",
              "      <td>2024-01-10 20:57:00</td>\n",
              "    </tr>\n",
              "  </tbody>\n",
              "</table>\n",
              "</div>\n",
              "    <div class=\"colab-df-buttons\">\n",
              "\n",
              "  <div class=\"colab-df-container\">\n",
              "    <button class=\"colab-df-convert\" onclick=\"convertToInteractive('df-46677fcc-c01b-4e5e-8270-537ed6237f46')\"\n",
              "            title=\"Convert this dataframe to an interactive table.\"\n",
              "            style=\"display:none;\">\n",
              "\n",
              "  <svg xmlns=\"http://www.w3.org/2000/svg\" height=\"24px\" viewBox=\"0 -960 960 960\">\n",
              "    <path d=\"M120-120v-720h720v720H120Zm60-500h600v-160H180v160Zm220 220h160v-160H400v160Zm0 220h160v-160H400v160ZM180-400h160v-160H180v160Zm440 0h160v-160H620v160ZM180-180h160v-160H180v160Zm440 0h160v-160H620v160Z\"/>\n",
              "  </svg>\n",
              "    </button>\n",
              "\n",
              "  <style>\n",
              "    .colab-df-container {\n",
              "      display:flex;\n",
              "      gap: 12px;\n",
              "    }\n",
              "\n",
              "    .colab-df-convert {\n",
              "      background-color: #E8F0FE;\n",
              "      border: none;\n",
              "      border-radius: 50%;\n",
              "      cursor: pointer;\n",
              "      display: none;\n",
              "      fill: #1967D2;\n",
              "      height: 32px;\n",
              "      padding: 0 0 0 0;\n",
              "      width: 32px;\n",
              "    }\n",
              "\n",
              "    .colab-df-convert:hover {\n",
              "      background-color: #E2EBFA;\n",
              "      box-shadow: 0px 1px 2px rgba(60, 64, 67, 0.3), 0px 1px 3px 1px rgba(60, 64, 67, 0.15);\n",
              "      fill: #174EA6;\n",
              "    }\n",
              "\n",
              "    .colab-df-buttons div {\n",
              "      margin-bottom: 4px;\n",
              "    }\n",
              "\n",
              "    [theme=dark] .colab-df-convert {\n",
              "      background-color: #3B4455;\n",
              "      fill: #D2E3FC;\n",
              "    }\n",
              "\n",
              "    [theme=dark] .colab-df-convert:hover {\n",
              "      background-color: #434B5C;\n",
              "      box-shadow: 0px 1px 3px 1px rgba(0, 0, 0, 0.15);\n",
              "      filter: drop-shadow(0px 1px 2px rgba(0, 0, 0, 0.3));\n",
              "      fill: #FFFFFF;\n",
              "    }\n",
              "  </style>\n",
              "\n",
              "    <script>\n",
              "      const buttonEl =\n",
              "        document.querySelector('#df-46677fcc-c01b-4e5e-8270-537ed6237f46 button.colab-df-convert');\n",
              "      buttonEl.style.display =\n",
              "        google.colab.kernel.accessAllowed ? 'block' : 'none';\n",
              "\n",
              "      async function convertToInteractive(key) {\n",
              "        const element = document.querySelector('#df-46677fcc-c01b-4e5e-8270-537ed6237f46');\n",
              "        const dataTable =\n",
              "          await google.colab.kernel.invokeFunction('convertToInteractive',\n",
              "                                                    [key], {});\n",
              "        if (!dataTable) return;\n",
              "\n",
              "        const docLinkHtml = 'Like what you see? Visit the ' +\n",
              "          '<a target=\"_blank\" href=https://colab.research.google.com/notebooks/data_table.ipynb>data table notebook</a>'\n",
              "          + ' to learn more about interactive tables.';\n",
              "        element.innerHTML = '';\n",
              "        dataTable['output_type'] = 'display_data';\n",
              "        await google.colab.output.renderOutput(dataTable, element);\n",
              "        const docLink = document.createElement('div');\n",
              "        docLink.innerHTML = docLinkHtml;\n",
              "        element.appendChild(docLink);\n",
              "      }\n",
              "    </script>\n",
              "  </div>\n",
              "\n",
              "\n",
              "    </div>\n",
              "  </div>\n"
            ],
            "application/vnd.google.colaboratory.intrinsic+json": {
              "type": "dataframe",
              "summary": "{\n  \"name\": \"df\",\n  \"rows\": 5,\n  \"fields\": [\n    {\n      \"column\": \"user_id\",\n      \"properties\": {\n        \"dtype\": \"number\",\n        \"std\": 1,\n        \"min\": 9456,\n        \"max\": 9460,\n        \"num_unique_values\": 5,\n        \"samples\": [\n          9457,\n          9460,\n          9458\n        ],\n        \"semantic_type\": \"\",\n        \"description\": \"\"\n      }\n    },\n    {\n      \"column\": \"variant\",\n      \"properties\": {\n        \"dtype\": \"category\",\n        \"num_unique_values\": 1,\n        \"samples\": [\n          \"Treatment\"\n        ],\n        \"semantic_type\": \"\",\n        \"description\": \"\"\n      }\n    },\n    {\n      \"column\": \"conversion\",\n      \"properties\": {\n        \"dtype\": \"number\",\n        \"std\": 0,\n        \"min\": 0,\n        \"max\": 0,\n        \"num_unique_values\": 1,\n        \"samples\": [\n          0\n        ],\n        \"semantic_type\": \"\",\n        \"description\": \"\"\n      }\n    },\n    {\n      \"column\": \"revenue\",\n      \"properties\": {\n        \"dtype\": \"number\",\n        \"std\": 0.0,\n        \"min\": 0.0,\n        \"max\": 0.0,\n        \"num_unique_values\": 1,\n        \"samples\": [\n          0.0\n        ],\n        \"semantic_type\": \"\",\n        \"description\": \"\"\n      }\n    },\n    {\n      \"column\": \"timestamp\",\n      \"properties\": {\n        \"dtype\": \"date\",\n        \"min\": \"2024-01-10 20:45:00\",\n        \"max\": \"2024-01-10 20:57:00\",\n        \"num_unique_values\": 5,\n        \"samples\": [\n          \"2024-01-10 20:48:00\"\n        ],\n        \"semantic_type\": \"\",\n        \"description\": \"\"\n      }\n    }\n  ]\n}"
            }
          },
          "metadata": {},
          "execution_count": 4
        }
      ],
      "source": [
        "# checking last few rows also\n",
        "df.tail()"
      ],
      "id": "9hM7Rkf8DJGS"
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "id": "NZXFOvldDJGT",
        "outputId": "89690a54-4de7-432d-c1ef-45bf1970a28b"
      },
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "<class 'pandas.core.frame.DataFrame'>\n",
            "RangeIndex: 9460 entries, 0 to 9459\n",
            "Data columns (total 5 columns):\n",
            " #   Column      Non-Null Count  Dtype         \n",
            "---  ------      --------------  -----         \n",
            " 0   user_id     9460 non-null   int64         \n",
            " 1   variant     9460 non-null   object        \n",
            " 2   conversion  9460 non-null   int64         \n",
            " 3   revenue     9460 non-null   float64       \n",
            " 4   timestamp   9460 non-null   datetime64[ns]\n",
            "dtypes: datetime64[ns](1), float64(1), int64(2), object(1)\n",
            "memory usage: 369.7+ KB\n"
          ]
        }
      ],
      "source": [
        "df.info()"
      ],
      "id": "NZXFOvldDJGT"
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/",
          "height": 241
        },
        "id": "MdIP5-wuDJGU",
        "outputId": "b0c64eaf-1008-46f8-93e1-2d5f6331362c"
      },
      "outputs": [
        {
          "output_type": "execute_result",
          "data": {
            "text/plain": [
              "user_id       0\n",
              "variant       0\n",
              "conversion    0\n",
              "revenue       0\n",
              "timestamp     0\n",
              "dtype: int64"
            ],
            "text/html": [
              "<div>\n",
              "<style scoped>\n",
              "    .dataframe tbody tr th:only-of-type {\n",
              "        vertical-align: middle;\n",
              "    }\n",
              "\n",
              "    .dataframe tbody tr th {\n",
              "        vertical-align: top;\n",
              "    }\n",
              "\n",
              "    .dataframe thead th {\n",
              "        text-align: right;\n",
              "    }\n",
              "</style>\n",
              "<table border=\"1\" class=\"dataframe\">\n",
              "  <thead>\n",
              "    <tr style=\"text-align: right;\">\n",
              "      <th></th>\n",
              "      <th>0</th>\n",
              "    </tr>\n",
              "  </thead>\n",
              "  <tbody>\n",
              "    <tr>\n",
              "      <th>user_id</th>\n",
              "      <td>0</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>variant</th>\n",
              "      <td>0</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>conversion</th>\n",
              "      <td>0</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>revenue</th>\n",
              "      <td>0</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>timestamp</th>\n",
              "      <td>0</td>\n",
              "    </tr>\n",
              "  </tbody>\n",
              "</table>\n",
              "</div><br><label><b>dtype:</b> int64</label>"
            ]
          },
          "metadata": {},
          "execution_count": 6
        }
      ],
      "source": [
        "# checking how many nulls are there\n",
        "df.isnull().sum()"
      ],
      "id": "MdIP5-wuDJGU"
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "id": "Fb-bAST2DJGV",
        "outputId": "ef550c73-42c8-4b10-979d-fa2dcd3ca7da"
      },
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "rows: 9460\n",
            "columns: 5\n"
          ]
        }
      ],
      "source": [
        "# good no missing values\n",
        "# now checking the shape\n",
        "print('rows:', df.shape[0])\n",
        "print('columns:', df.shape[1])"
      ],
      "id": "Fb-bAST2DJGV"
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/",
          "height": 178
        },
        "id": "L_kBiw57DJGW",
        "outputId": "50291f2d-a2cf-4a33-bf49-73ddd8388cc1"
      },
      "outputs": [
        {
          "output_type": "execute_result",
          "data": {
            "text/plain": [
              "variant\n",
              "Treatment    4740\n",
              "Control      4720\n",
              "Name: count, dtype: int64"
            ],
            "text/html": [
              "<div>\n",
              "<style scoped>\n",
              "    .dataframe tbody tr th:only-of-type {\n",
              "        vertical-align: middle;\n",
              "    }\n",
              "\n",
              "    .dataframe tbody tr th {\n",
              "        vertical-align: top;\n",
              "    }\n",
              "\n",
              "    .dataframe thead th {\n",
              "        text-align: right;\n",
              "    }\n",
              "</style>\n",
              "<table border=\"1\" class=\"dataframe\">\n",
              "  <thead>\n",
              "    <tr style=\"text-align: right;\">\n",
              "      <th></th>\n",
              "      <th>count</th>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>variant</th>\n",
              "      <th></th>\n",
              "    </tr>\n",
              "  </thead>\n",
              "  <tbody>\n",
              "    <tr>\n",
              "      <th>Treatment</th>\n",
              "      <td>4740</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>Control</th>\n",
              "      <td>4720</td>\n",
              "    </tr>\n",
              "  </tbody>\n",
              "</table>\n",
              "</div><br><label><b>dtype:</b> int64</label>"
            ]
          },
          "metadata": {},
          "execution_count": 8
        }
      ],
      "source": [
        "# how many people in each group\n",
        "df['variant'].value_counts()"
      ],
      "id": "L_kBiw57DJGW"
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/",
          "height": 300
        },
        "id": "Tj3n1WouDJGX",
        "outputId": "34697828-bf12-4513-d023-e18120213e59"
      },
      "outputs": [
        {
          "output_type": "execute_result",
          "data": {
            "text/plain": [
              "           user_id   conversion      revenue                      timestamp\n",
              "count  9460.000000  9460.000000  9460.000000                           9460\n",
              "mean   4730.500000     0.124630     4.651108  2024-01-05 22:13:31.902748416\n",
              "min       1.000000     0.000000     0.000000            2024-01-01 00:00:00\n",
              "25%    2365.750000     0.000000     0.000000            2024-01-03 11:06:00\n",
              "50%    4730.500000     0.000000     0.000000            2024-01-05 22:13:30\n",
              "75%    7095.250000     0.000000     0.000000            2024-01-08 09:21:00\n",
              "max    9460.000000     1.000000    79.790587            2024-01-10 20:57:00\n",
              "std    2731.011107     0.330316    13.144332                            NaN"
            ],
            "text/html": [
              "\n",
              "  <div id=\"df-b8955013-f852-44ac-b215-3a0ce2a49509\" class=\"colab-df-container\">\n",
              "    <div>\n",
              "<style scoped>\n",
              "    .dataframe tbody tr th:only-of-type {\n",
              "        vertical-align: middle;\n",
              "    }\n",
              "\n",
              "    .dataframe tbody tr th {\n",
              "        vertical-align: top;\n",
              "    }\n",
              "\n",
              "    .dataframe thead th {\n",
              "        text-align: right;\n",
              "    }\n",
              "</style>\n",
              "<table border=\"1\" class=\"dataframe\">\n",
              "  <thead>\n",
              "    <tr style=\"text-align: right;\">\n",
              "      <th></th>\n",
              "      <th>user_id</th>\n",
              "      <th>conversion</th>\n",
              "      <th>revenue</th>\n",
              "      <th>timestamp</th>\n",
              "    </tr>\n",
              "  </thead>\n",
              "  <tbody>\n",
              "    <tr>\n",
              "      <th>count</th>\n",
              "      <td>9460.000000</td>\n",
              "      <td>9460.000000</td>\n",
              "      <td>9460.000000</td>\n",
              "      <td>9460</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>mean</th>\n",
              "      <td>4730.500000</td>\n",
              "      <td>0.124630</td>\n",
              "      <td>4.651108</td>\n",
              "      <td>2024-01-05 22:13:31.902748416</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>min</th>\n",
              "      <td>1.000000</td>\n",
              "      <td>0.000000</td>\n",
              "      <td>0.000000</td>\n",
              "      <td>2024-01-01 00:00:00</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>25%</th>\n",
              "      <td>2365.750000</td>\n",
              "      <td>0.000000</td>\n",
              "      <td>0.000000</td>\n",
              "      <td>2024-01-03 11:06:00</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>50%</th>\n",
              "      <td>4730.500000</td>\n",
              "      <td>0.000000</td>\n",
              "      <td>0.000000</td>\n",
              "      <td>2024-01-05 22:13:30</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>75%</th>\n",
              "      <td>7095.250000</td>\n",
              "      <td>0.000000</td>\n",
              "      <td>0.000000</td>\n",
              "      <td>2024-01-08 09:21:00</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>max</th>\n",
              "      <td>9460.000000</td>\n",
              "      <td>1.000000</td>\n",
              "      <td>79.790587</td>\n",
              "      <td>2024-01-10 20:57:00</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>std</th>\n",
              "      <td>2731.011107</td>\n",
              "      <td>0.330316</td>\n",
              "      <td>13.144332</td>\n",
              "      <td>NaN</td>\n",
              "    </tr>\n",
              "  </tbody>\n",
              "</table>\n",
              "</div>\n",
              "    <div class=\"colab-df-buttons\">\n",
              "\n",
              "  <div class=\"colab-df-container\">\n",
              "    <button class=\"colab-df-convert\" onclick=\"convertToInteractive('df-b8955013-f852-44ac-b215-3a0ce2a49509')\"\n",
              "            title=\"Convert this dataframe to an interactive table.\"\n",
              "            style=\"display:none;\">\n",
              "\n",
              "  <svg xmlns=\"http://www.w3.org/2000/svg\" height=\"24px\" viewBox=\"0 -960 960 960\">\n",
              "    <path d=\"M120-120v-720h720v720H120Zm60-500h600v-160H180v160Zm220 220h160v-160H400v160Zm0 220h160v-160H400v160ZM180-400h160v-160H180v160Zm440 0h160v-160H620v160ZM180-180h160v-160H180v160Zm440 0h160v-160H620v160Z\"/>\n",
              "  </svg>\n",
              "    </button>\n",
              "\n",
              "  <style>\n",
              "    .colab-df-container {\n",
              "      display:flex;\n",
              "      gap: 12px;\n",
              "    }\n",
              "\n",
              "    .colab-df-convert {\n",
              "      background-color: #E8F0FE;\n",
              "      border: none;\n",
              "      border-radius: 50%;\n",
              "      cursor: pointer;\n",
              "      display: none;\n",
              "      fill: #1967D2;\n",
              "      height: 32px;\n",
              "      padding: 0 0 0 0;\n",
              "      width: 32px;\n",
              "    }\n",
              "\n",
              "    .colab-df-convert:hover {\n",
              "      background-color: #E2EBFA;\n",
              "      box-shadow: 0px 1px 2px rgba(60, 64, 67, 0.3), 0px 1px 3px 1px rgba(60, 64, 67, 0.15);\n",
              "      fill: #174EA6;\n",
              "    }\n",
              "\n",
              "    .colab-df-buttons div {\n",
              "      margin-bottom: 4px;\n",
              "    }\n",
              "\n",
              "    [theme=dark] .colab-df-convert {\n",
              "      background-color: #3B4455;\n",
              "      fill: #D2E3FC;\n",
              "    }\n",
              "\n",
              "    [theme=dark] .colab-df-convert:hover {\n",
              "      background-color: #434B5C;\n",
              "      box-shadow: 0px 1px 3px 1px rgba(0, 0, 0, 0.15);\n",
              "      filter: drop-shadow(0px 1px 2px rgba(0, 0, 0, 0.3));\n",
              "      fill: #FFFFFF;\n",
              "    }\n",
              "  </style>\n",
              "\n",
              "    <script>\n",
              "      const buttonEl =\n",
              "        document.querySelector('#df-b8955013-f852-44ac-b215-3a0ce2a49509 button.colab-df-convert');\n",
              "      buttonEl.style.display =\n",
              "        google.colab.kernel.accessAllowed ? 'block' : 'none';\n",
              "\n",
              "      async function convertToInteractive(key) {\n",
              "        const element = document.querySelector('#df-b8955013-f852-44ac-b215-3a0ce2a49509');\n",
              "        const dataTable =\n",
              "          await google.colab.kernel.invokeFunction('convertToInteractive',\n",
              "                                                    [key], {});\n",
              "        if (!dataTable) return;\n",
              "\n",
              "        const docLinkHtml = 'Like what you see? Visit the ' +\n",
              "          '<a target=\"_blank\" href=https://colab.research.google.com/notebooks/data_table.ipynb>data table notebook</a>'\n",
              "          + ' to learn more about interactive tables.';\n",
              "        element.innerHTML = '';\n",
              "        dataTable['output_type'] = 'display_data';\n",
              "        await google.colab.output.renderOutput(dataTable, element);\n",
              "        const docLink = document.createElement('div');\n",
              "        docLink.innerHTML = docLinkHtml;\n",
              "        element.appendChild(docLink);\n",
              "      }\n",
              "    </script>\n",
              "  </div>\n",
              "\n",
              "\n",
              "    </div>\n",
              "  </div>\n"
            ],
            "application/vnd.google.colaboratory.intrinsic+json": {
              "type": "dataframe",
              "summary": "{\n  \"name\": \"df\",\n  \"rows\": 8,\n  \"fields\": [\n    {\n      \"column\": \"user_id\",\n      \"properties\": {\n        \"dtype\": \"number\",\n        \"std\": 3409.124974191508,\n        \"min\": 1.0,\n        \"max\": 9460.0,\n        \"num_unique_values\": 6,\n        \"samples\": [\n          9460.0,\n          4730.5,\n          2731.011107020011\n        ],\n        \"semantic_type\": \"\",\n        \"description\": \"\"\n      }\n    },\n    {\n      \"column\": \"conversion\",\n      \"properties\": {\n        \"dtype\": \"number\",\n        \"std\": 3344.5416066819735,\n        \"min\": 0.0,\n        \"max\": 9460.0,\n        \"num_unique_values\": 5,\n        \"samples\": [\n          0.12463002114164905,\n          0.33031638270541286,\n          0.0\n        ],\n        \"semantic_type\": \"\",\n        \"description\": \"\"\n      }\n    },\n    {\n      \"column\": \"revenue\",\n      \"properties\": {\n        \"dtype\": \"number\",\n        \"std\": 3339.7974620490013,\n        \"min\": 0.0,\n        \"max\": 9460.0,\n        \"num_unique_values\": 5,\n        \"samples\": [\n          4.651107549500238,\n          13.144331616992131,\n          0.0\n        ],\n        \"semantic_type\": \"\",\n        \"description\": \"\"\n      }\n    },\n    {\n      \"column\": \"timestamp\",\n      \"properties\": {\n        \"dtype\": \"date\",\n        \"min\": \"1970-01-01 00:00:00.000009460\",\n        \"max\": \"2024-01-10 20:57:00\",\n        \"num_unique_values\": 7,\n        \"samples\": [\n          \"9460\",\n          \"2024-01-05 22:13:31.902748416\",\n          \"2024-01-08 09:21:00\"\n        ],\n        \"semantic_type\": \"\",\n        \"description\": \"\"\n      }\n    }\n  ]\n}"
            }
          },
          "metadata": {},
          "execution_count": 9
        }
      ],
      "source": [
        "# basic statistics\n",
        "df.describe()"
      ],
      "id": "Tj3n1WouDJGX"
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "id": "DCIXtgs5DJGZ",
        "outputId": "98e53996-3c7a-4307-9a50-20532518fd42"
      },
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "Control group:\n",
            "  total users     : 4720\n",
            "  total converted : 541\n",
            "\n",
            "Treatment group:\n",
            "  total users     : 4740\n",
            "  total converted : 638\n"
          ]
        }
      ],
      "source": [
        "# counting conversions in each group\n",
        "control_group   = df[df['variant'] == 'Control']\n",
        "treatment_group = df[df['variant'] == 'Treatment']\n",
        "\n",
        "control_converted   = control_group['conversion'].sum()\n",
        "treatment_converted = treatment_group['conversion'].sum()\n",
        "\n",
        "print('Control group:')\n",
        "print('  total users     :', len(control_group))\n",
        "print('  total converted :', control_converted)\n",
        "\n",
        "print()\n",
        "print('Treatment group:')\n",
        "print('  total users     :', len(treatment_group))\n",
        "print('  total converted :', treatment_converted)"
      ],
      "id": "DCIXtgs5DJGZ"
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "id": "RK79-nh_DJGb",
        "outputId": "642aa530-d709-4757-e2f8-cea30dfc09b4"
      },
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "control conversion rate   : 11.46 %\n",
            "treatment conversion rate : 13.46 %\n",
            "\n",
            "difference: 1.9981 %\n"
          ]
        }
      ],
      "source": [
        "# calculating conversion rate\n",
        "control_cr   = control_group['conversion'].mean()\n",
        "treatment_cr = treatment_group['conversion'].mean()\n",
        "\n",
        "print('control conversion rate   :', round(control_cr * 100, 2), '%')\n",
        "print('treatment conversion rate :', round(treatment_cr * 100, 2), '%')\n",
        "\n",
        "# difference between them\n",
        "diff = treatment_cr - control_cr\n",
        "print()\n",
        "print('difference:', round(diff * 100, 4), '%')"
      ],
      "id": "RK79-nh_DJGb"
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/",
          "height": 507
        },
        "id": "Tj_2lmVKDJGd",
        "outputId": "47181c53-02e9-413f-f175-dd0dc6ac3079"
      },
      "outputs": [
        {
          "output_type": "display_data",
          "data": {
            "text/plain": [
              "<Figure size 700x500 with 1 Axes>"
            ],
            "image/png": "iVBORw0KGgoAAAANSUhEUgAAArIAAAHqCAYAAAD4TK2HAAAAOnRFWHRTb2Z0d2FyZQBNYXRwbG90bGliIHZlcnNpb24zLjEwLjAsIGh0dHBzOi8vbWF0cGxvdGxpYi5vcmcvlHJYcgAAAAlwSFlzAAAPYQAAD2EBqD+naQAAZX9JREFUeJzt3XucjPX///HnNbNHez5gdyOHkGMoUiEURSWUbycJpVJKUj6lg0OSUh9JoYNPSYdPfX5F6SAhko7ioxKJZR22FmvX7MEeZ96/P7SzO3aWHZ9du5PH/XZzu5nX9b6u6/Waa+fa177nmmssY4wRAAAA4GdsNZ0AAAAAcCJoZAEAAOCXaGQBAADgl2hkAQAA4JdoZAEAAOCXaGQBAADgl2hkAQAA4JdoZAEAAOCXaGQBAADgl2hkARxXz5491bhx45pOA39TKSkpsixLkydPrulUAPgZGllA0uHDhzVr1ix1795dsbGxCgwMVP369XXZZZdpwYIFKi4urukUT3mTJ0+WZVnufzabTbGxsbr44ou1ZMmS/2nbGzdu1OTJk5WSklI1yVaR4uJivfrqq+rTp4/q1q2roKAgxcXFqVevXnr++ed1+PDhas+htj431WX16tUeP2fH+lcTf9wtWLBAs2bNOun7rQr+nDtqr4CaTgCoadu3b9fll1+u33//Xb1799aECRMUHx+v/fv3a8WKFRoxYoQ2b96sGTNm1HSqNebzzz+XMaam05AkPfbYY2rSpImKi4uVnJysl156SQMGDNBbb72lG2644YS2uXHjRk2ZMqVWzTwfOHBAV155pb777jt16dJFY8eOVWJiog4dOqQ1a9bo3nvv1VdffaX//Oc/1ZpHbXxuqlOrVq30xhtveMRefvllffXVV3r22WcVHx/vjoeHh5/s9LRgwQKlpKRo7NixJ33f/yt/zh21F40sTml5eXm64oortGPHDr3//vu66qqrPJY/8MADWrdundatW1dDGVaP7OxsRUREVHp8UFBQNWbjm379+qlTp07ux4MHD1aHDh00ffr0E25kaxtjjAYPHqzvvvtOs2fP1t133+2xfNy4cdq2bZv+3//7fzWUYcWcTqcKCgpUp06dmk7lhNSvX1833nijR2zFihX66quvNHDgwOM2876+tgD8jwxwCps9e7aRZB544AGf1lu8eLG54IILTJ06dUxYWJi54IILzAcffFBuXKNGjUyPHj3Mli1bzGWXXWbCw8NNZGSkufrqq82ff/7pHjd37lwjyXz44YfltuF0Os1pp51m2rdv7xFft26dGThwoImLizNBQUGmRYsW5vHHHzdFRUUe43r06GEaNWpkkpOTzdVXX21iYmJMyUvf6XSaZ5991rRr186Eh4ebiIgI06JFC3PzzTebwsLCcts42pdffml69+5tIiMjTUhIiOnYsaOZP39+uXEl66empprrrrvOREdHm9DQUHPJJZeYrVu3HvO5LjFp0iQjyaxbt67csvj4eBMcHOwRS01NNePGjTPt27c30dHRJjg42LRq1co8+eSTpri4uNx2j/43bNgw95j8/Hwzbdo007p1axMcHGyioqLMFVdcYTZs2FCp3H21ZMkSI8lce+21Pq1X1cfjeM/Na6+9ZiSZ5cuXm8cee8w0bdrUBAQEmNdee80YY0xOTo558MEHTdOmTU1QUJCpX7++GTp0qElJSfHIZ+fOnUaSmTRp0jHr+/TTT40k89xzz3ldft5555n4+Hj3z+6mTZvM4MGDTVJSknv/PXv2NB9//HEln9Ejhg0bZiSZnTt3es35nXfeMWeffbYJCQnx+LlZvny56dOnj4mKijLBwcGmXbt2Zt68eeW2v2zZMnPNNdeYJk2amJCQEBMVFWX69OljVq9e7TGuUaNGXo/HqlWrjDGlx3Xnzp1m4MCBJioqykRHR5thw4aZ7Oxs43Q6zbRp00zjxo1NcHCw6dixo1m7dm25fFwul5k7d645++yzTWhoqAkLCzM9e/Y0X3zxhce4ss/BRx99ZDp16mSCg4NNQkKCuf/++z3ORcfLHThRzMjilPbee+9Jkm677bZKrzN37lyNHj1aLVu21MSJEyUdects4MCBeumll8ptKzU1VT179tSgQYP09NNP66efftJLL72krKwsff7555Kk6667Tvfee68WLlyoK6+80mP9lStXKjU1Vffdd5879sknn+iqq65Ss2bNdN999yk2NlbffvutJk6cqI0bN5abqcvJyVGPHj3UtWtXTZs2Tfv375ckTZs2TRMnTlT//v01atQo2e127dy5U0uWLFFBQYECAwMrfB4++ugjDRo0SAkJCbrvvvsUERGhd955RyNHjtSOHTs0bdo0j/G5ubm68MILdd555+mJJ57Qzp079dxzz2nAgAHatGmT7HZ7pY9BWZmZmcrIyFD9+vU94j///LMWLVqkQYMG6YwzzlBRUZE+++wzPfjgg9qxY4deeuklSdJVV12lP//8Uy+//LIeeughtWrVSpJ0xhlnSJKKiorUt29fffPNNxo6dKjuuusuORwOvfLKK+ratavWrFnjMUNcFU7k57I6jsfxnpsS999/v4qKinTrrbcqMjJSZ555poqKinTppZfq66+/1uDBg3Xfffdp27Ztmjdvnj7//HP9+OOPatCggU/PyyWXXKKEhAQtXLhQY8aM8Vi2bds2fffddxozZowCAwN18OBBXXTRRZKkUaNGqVGjRkpPT9ePP/6o77//XpdffrlP+67IBx98oNmzZ+uOO+7QqFGjFBkZKenI5QijRo3Seeedp4cfflhhYWFavny57rjjDiUnJ+vpp592b2PBggXKyMjQTTfdpAYNGig1NVXz58/XxRdfrFWrVql79+6SpFmzZmnChAlKT0/Xs88+616/5LhIR47rRRddpB49eujJJ5/UunXr9Oqrryo/P19xcXH6/vvvdffdd6uoqEjPPPOM+vfvr127dnnMIg8dOlT//ve/NXjwYI0YMUIFBQV666231KdPHy1atKjcOerTTz/V3LlzNWrUKN1888368MMP9cwzzygmJkYPPfRQpXMHTkhNd9JATYqNjTWRkZGVHp+RkWHCwsLMGWecYRwOhzvucDhM06ZNTXh4uMnMzHTHS2Yh3n33XY/t3HnnnUaS+e2339yxwYMHm+DgYJORkeEx9sYbbzQBAQFm3759xhhj8vLyTP369U337t3Lzb7OnDmz3CxHjx49jCTz8MMPl6unY8eOplWrVset++gZ2eLiYnP66aebqKgok5qa6o4XFBSYCy64wNhsNvP777+Xy+Gpp57y2O6MGTOMJPPZZ58dN4eS2cEVK1aYAwcOmD///NOsXbvW9OzZ00gy48eP9xh/+PBh43K5ym3nxhtvNDabzfzxxx/uWMnMorfZoZLn9OgcHQ6HadiwoenRo8dxc/fV2WefbSSZgwcPVmp8dR6PYz03JctatGhhcnNzPZa9/PLLXo/Lxx9/bCSZG2+80R2r7IysMcbcf//9RpL59ddfPeKPPPKIkWTWr19vjDHmww8/9PraOxHHmpENCAgwmzdv9hj/xx9/mODgYHP99deX29aYMWOMzWYzycnJ7lhOTk65cWlpaSYuLs7069fPI17RuyMlyySZGTNmeMQHDRpkLMsy55xzjsc7LSXP0YsvvuiOLVq0yEgyL730ksc2ioqKzDnnnGMaN27sfl2VPAd16tTxeG5cLpdp06aNSUhIqHTuwInirgU4pWVlZfl0Pdvy5cuVm5urMWPGuGdeJCkyMlJjxoxRTk6OVqxY4bFOUlKSrrnmGo9YyUzRtm3b3LFhw4apoKBA7777rjuWk5OjxYsXq2/fvqpXr547h3379mnEiBE6dOiQ0tPT3f8uu+wySXLP9JZ1//33l4tFRUUpNTVVa9eurfRzIEnr16/X7t27dfPNNyspKckdDwoK0j/+8Q+5XC59+OGHHuvYbLZys2jenofj6d27t+rWravExER169ZN3377rR544AE98cQTHuNCQ0NlWZYkqbCwUBkZGUpPT9ell14ql8ulH3/8sVL7e/PNN9WyZUudc845Hs91YWGh+vTpo7Vr1yovL6/S+VdGVlaWJHn8jB1LTR4PSbrjjjvKXRO7ePFi2Ww2TZgwwSN++eWXq0OHDvrwww/lcrl82o905HUiSQsXLnTHjDF688031bZtW5199tmSjvxsS9LSpUvdz2d1uPzyy8vNKr733nsqKCjQLbfc4vEzk56erv79+8vlcnmcJ8LCwtz/z8nJ0cGDB2W329WlSxd9//33PuVjt9vLXVPdvXt3GWM0atQoj3dZSmZ6yx7vN998UxERERo4cKBH3ocOHVL//v2VkpJS7ufj6GuHLctSr169lJaWppycHJ/yB3zFpQU4pUVGRio7O7vS43fu3ClJatOmTbllJbEdO3Z4xJs2bVpubFxcnCTp4MGD7lhJs7pw4UKNGjVKkvT+++8rNzdXN910k3vcli1bJEk333xzhXnu27fP43HdunUVHR1dbtwTTzyhgQMHqnv37kpKSlLPnj11+eWXa/Dgwcf8gNeJPA9JSUkKCQnxiHl7Ho5nzpw5atGihQ4fPqxVq1Zp9uzZyszMVECA5+msuLhYTz75pBYuXKjt27eXu+tCZmZmpfa3ZcsW5eXlqW7duhWOSU9PV8OGDb0uK2miywoPDz/mJ95LGtjs7GzFxMQcN8eaPB6S1KJFC685JSUlec2/TZs22rhxo9LT091/oFVWSbP61ltv6YknnpDNZtOaNWuUkpLicWeRHj166KabbtKCBQv01ltvqXPnzurdu7euvfZatW7d2qd9Hou32kteo717965wvbKv0eTkZD388MNatmyZDh065DGu5I+xykpMTCx3XEuOQZMmTbzGyx7vLVu2KDs7u9ylOkfnXrbu453jauLuDjh10MjilNa2bVutWbNGO3bs8HoyrgrHuvazbHMVEBCgG264QbNmzdL27dvVrFkzLVy4UDExMR7XpJWs8/TTT6tDhw5et1t2Vk5ShZ8gP//885WcnKxly5Zp1apVWrVqld5++209/vjjWrt2rWJjYytb5nFV9nk4nnPPPdd9TeqVV16p+vXra8KECerYsaP7DwDpyCf7n3/+eV177bV6+OGHVa9ePQUGBmrDhg164IEHKj0baIxRu3btNHPmzArHHKvJ/eabb9SrVy+P2KRJk4558/+2bdtqw4YN+u9//+ueJa1qVXU8pIp/vqrLTTfdpLFjx+qLL75Q7969tXDhQtnt9nJ3G3j99dc1fvx4LV26VF999ZX++c9/atq0aZo1a5buuuuuKsnFW+0lz9/ChQuVmJjodb2S801OTo4uvPBC5ebmauzYsWrXrp0iIiJks9k0ffp0ffHFFz7lc6zjWtGyssfbGKO6devq7bffrnA7bdu2rfQ+ff1ZAnxFI4tT2tVXX601a9Zo/vz55d6a9qbkl8+vv/6qiy++2GPZ5s2bPcaciGHDhmnWrFlauHChbr31Vq1evVq33XabgoOD3WOaN28u6cjbkcea8ams8PBwXX311br66qsllX6Y7V//+pfGjx/vdZ2yz8PRquJ58MV9992nf/3rX3rkkUd0ww03uGcz33jjDV144YV65513PMZv37693DaONevVvHlzHThwQBdddJFsNt+vxmrfvr2WL1/uETvec3P11Vdr4cKFmj9/fqUa2eo8Hr7OCJbN6bPPPtOhQ4fKvRuwefNmRUZGetyT1Rc33HCDxo8fr4ULF6pr165677331KdPH69NY9u2bdW2bVuNHz9ehw4dUpcuXfTggw9q9OjRJ1zb8ZS8RuPj44/7Gl25cqX++OMPvfrqqxoxYoTHskceeaTc+OrKuUTz5s31+++/67zzzqvymdTqzh2nJq6RxSlt5MiROvPMM/XMM8+Uu4awxPr16zV37lxJUp8+fRQWFqbnn3/e45KE7OxsPf/88woPD1efPn1OOJ8OHTrorLPO0ptvvqk33nhDLpfLfU1giUsvvVT16tXTk08+We4ta+nIvXEre7lEenp6uVjJNYbetl12zOmnn67XXntNaWlp7nhRUZGefvppWZalAQMGVCqH/1VgYKAeeughHTx4ULNnz3bH7XZ7udmg3Nxcj09Mlyj5he2t5ptuuklpaWkVzsgefRnH0WJiYtS7d2+Pf8drKvv3768LL7xQ//73v90/e0fbvn27pk+fLql6j8exnptjGThwoFwul5588kmP+NKlS/Xf//5XV1555Qn9YSAdmQHv16+fFi1apLfeektZWVnlXicZGRnlZt2jo6PVpEkTHT58WPn5+Se078q45pprFBwcrEmTJnm9ftrhcKigoEBS6Wzm0T+rn3/+udfrY8PDw5WZmVltM5033XSTXC5XuWubSxzv5/1Yqjt3nJqYkcUprU6dOvr44491+eWXa+DAgbrkkkvUp08fxcXF6cCBA1q1apWWLVumf/zjH5KO/CKcMWOGRo8erS5dumj48OGSjtw+Z/v27XrppZfcHzI5UcOGDdN9992np556Si1atNB5553nsTwsLEwLFy7UwIEDdeaZZ+rmm29Ws2bNdOjQIf32229atGiRFi9erJ49ex53X61atdJ5552nLl26KCkpyX2rpaCgIF133XUVrme32/XCCy9o0KBB6ty5s2677TZFRETo3Xff1XfffaeHHnrIPSt1MgwdOlSPPfaYZs6c6f4g3uDBg/XSSy/p2muvVe/evbVv3z69+uqr7mv3yurcubNsNpumTZumzMxMhYWFqUmTJurSpYvuueceLV++XOPHj9cXX3yhiy66SJGRkdq9e7dWrlypkJAQrVq1qkrrsSxL7733nvr376/Ro0frjTfe0JVXXqmEhAQdOnRIa9eu1ZIlS9yz6NV5PI713BzL8OHD9frrr+upp55SSkqKLrzwQm3fvl1z585V/fr1K/UOyLEMGzZMS5Ys0X333aeoqCgNHDjQY/nChQv17LPPatCgQWrWrJkCAwP15ZdfatmyZbrmmmsUGhr6P+3/WBo0aKB58+Zp5MiRatWqlYYOHapGjRrpwIED+uWXX/TBBx9o8+bNaty4sbp16+a+ZVpKSooaNGigjRs36o033lC7du30yy+/eGz7vPPO08cff6y77rpLF1xwgex2uy666CKfrzWuSMktt1544QVt2LBBV1xxheLj47V37159++232r59e7nrrSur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9u01f/58ffnllxoyZIj69eunxx57TKFHXRN6PD/++KN69erlfjxu3DhJ0rBhw7RgwQL94x//UG5urm677TYdOnRI3bp102effXZCTTMAAAD+Xio9I3vfffdpxIgRWrdunW6//XZNnTpVPXr00IYNGxQSEqKOHTtq6dKlPu28Z8+eMsaU+1dyra1lWXrssceUlpam/Px8rVixwn2XBAAAAJzaKt3ILliwQJ9++qneeecdrVu3Tm+88YakI7dLmTp1qhYtWqQnnnii2hIFAAAAyqp0IxsWFua+x9eePXvKvb3funVrffXVV1WbHQAAAFCBSjey06dPd3/YqkePHpo6dWp15gUAAAAcU6U/7DVkyBD17dtXO3bsUPPmzRUdHV2NaQEAAADH5tNdC+Li4hQXF1dduQAAAACVVqlLC0aNGuXxfdjH8u677+qtt976n5ICAAAAjqdSM7J169ZVmzZt1LVrV/Xv31+dOnVSUlKSQkJClJmZqc2bN2vt2rV65513lJSUpJdffrm68wYAAMAprlKN7NSpU3XXXXdp/vz5mjt3rjZv3uyxPCIiQr1799bLL7+svn37VkuiAAAAQFmVvka2fv36evjhh/Xwww8rMzNTu3fvVl5enuLj43XGGWfIsqzqzBMAAADw4NOHvUrExMQoJiamqnMBAAAAKq3S95EFAAAAahMaWQAAAPglGlkAAAD4JRpZAAAA+KUTamSLi4u1YsUKvfTSS8rOzpYk/fHHH8rJyanS5AAAAICK+HzXgl27dqlv377avXu3CgoK1KdPH0VEROipp55SQUGBXnzxxerIEwAAAPDg84zsPffco06dOikzM1OhoaHu+KBBg7Ry5coqTQ4AAACoiM8zsl999ZW++eYbBQUFecQbN26s1NTUKksMAAAAOBafZ2RdLpecTme5+N69exUREVElSQEAAADH43Mje8kll2jWrFnux5ZlKScnR5MmTdJll11WlbkBAAAAFfL50oJ//vOfuvTSS9W6dWvl5+frhhtu0LZt2xQfH69///vf1ZEjAAAAUI7PjWyDBg30008/6d1339VPP/2knJwc3XLLLRoyZIjHh78AAACA6uRzI7tmzRpdcMEFGjJkiIYMGeKOFxcXa82aNbrwwgurNEEAAADAG5+vke3Vq5cyMjLKxR0Oh3r16lUlSQEAAADH43Mja4yRZVnl4gcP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rj59+kiSQkJClJeXV7XZAQAAABXweUa2T58+GjlypDp27Kjff/9dl112mSTp119/VePGjas6PwAAAMArn2dk58yZowsuuEAHDhzQ+++/r7i4OEnS+vXrdf3111d5ggAAAIA3Ps3IFhcXa/bs2XrggQfUoEEDj2VTpkyp0sQAAACAY/FpRjYgIEAzZsxQcXFxdeUDAAAAVIrPlxZcfPHF+vLLL6sjFwAAAKDSfP6wV79+/fTggw/ql19+0TnnnKOwsDCP5VdeeWWVJQcAAABUxOdG9s4775QkzZw5s9wyy7LkdDr/96wAAACA4/C5kXW5XNWRBwAAAOATn6+RLSs/P7+q8gAAAAB84nMj63Q6NXXqVJ122mkKDw/Xjh07JEmPPvqo/vWvf1V5ggAAAIA3Pjey06ZN04IFCzRjxgwFBQW5423bttX8+fOrNDkAAACgIj43sgsXLtTLL7+sIUOGyG63u+Pt27fXb7/9VqXJAQAAABXxuZFNTU1Vs2bNysVdLpeKioqqJCkAAADgeHxuZFu3bq2vvvqqXPy9995Tx44dqyQpAAAA4Hh8vv3WxIkTNWzYMKWmpsrlcmnRokXaunWrFi5cqI8//rg6cgQAAADK8XlGdsCAAfroo4+0YsUKhYWFaeLEidqyZYs++ugj9enTpzpyBAAAAMrxeUZWkrp3767ly5dXdS4AAABApfk8Izty5EitXr26GlIBAAAAKs/nRvbAgQPq27evGjZsqPHjx2vjxo3VkBYAAABwbD43sh9++KH+/PNPPfroo1q3bp3OOecctWnTRk888YRSUlKqIUUAAACgPJ8bWUmKiYnRbbfdptWrV2vXrl0aPny43njjDa/3lwUAAACqwwk1siWKior0448/6vvvv1dKSorq169fVXkBAAAAx3RCjeyqVat06623qn79+ho+fLgiIyP18ccfa+/evVWdn1JTU3XjjTcqLi5OoaGhateunX788ccq3w8AAAD8i8+33zrttNOUkZGhvn376uWXX1b//v0VHBxcHbkpMzNTXbt2Va9evbR06VLVrVtX27ZtU0xMTLXsDwAAAP7D50Z28uTJ+r//+z9FR0dXQzqennrqKTVs2FCvvfaaO9akSZNq3y8AAABqP58vLbj11ltPShMrSUuWLFGnTp30f//3f6pXr546duyoV1555aTsGwAAALWbzzOyubm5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\n"
          },
          "metadata": {}
        }
      ],
      "source": [
        "# plot 1 - conversion rate comparison\n",
        "plt.figure(figsize=(7, 5))\n",
        "\n",
        "groups = ['Control', 'Treatment']\n",
        "rates  = [control_cr * 100, treatment_cr * 100]\n",
        "colors = ['steelblue', 'darkorange']\n",
        "\n",
        "bars = plt.bar(groups, rates, color=colors, width=0.5, edgecolor='black', linewidth=0.8)\n",
        "\n",
        "# adding the percentage on top of each bar\n",
        "for bar, rate in zip(bars, rates):\n",
        "    plt.text(bar.get_x() + bar.get_width()/2, bar.get_height() + 0.1,\n",
        "             f'{rate:.2f}%', ha='center', fontsize=11, fontweight='bold')\n",
        "\n",
        "plt.title('Conversion Rate - Control vs Treatment', fontsize=13)\n",
        "plt.ylabel('Conversion Rate (%)')\n",
        "plt.ylim(0, max(rates) + 2)\n",
        "plt.grid(axis='y', linestyle='--', alpha=0.5)\n",
        "plt.tight_layout()\n",
        "plt.show()"
      ],
      "id": "Tj_2lmVKDJGd"
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/",
          "height": 507
        },
        "id": "MZWIPW35DJGe",
        "outputId": "9ecfbc18-c4c7-4d8c-b942-0fe7e858e2e9"
      },
      "outputs": [
        {
          "output_type": "display_data",
          "data": {
            "text/plain": [
              "<Figure size 800x500 with 1 Axes>"
            ],
            "image/png": "iVBORw0KGgoAAAANSUhEUgAAAxUAAAHqCAYAAAByRmPvAAAAOnRFWHRTb2Z0d2FyZQBNYXRwbG90bGliIHZlcnNpb24zLjEwLjAsIGh0dHBzOi8vbWF0cGxvdGxpYi5vcmcvlHJYcgAAAAlwSFlzAAAPYQAAD2EBqD+naQAAa2xJREFUeJzt3Xl4Dff7//HXyb4ntiQoEksRtZSgQS2lQtGqtaq2ooso5UtbXWz9VJQutFV0Q3VFW20pam8tbS1d7EVptESoJpE9kvn9kV+G0wRJTpLj8Hxc11zXnJn33HPPnHOSuc+8Z8ZiGIYhAAAAACgiJ3snAAAAAMCxUVQAAAAAsAlFBQAAAACbUFQAAAAAsAlFBQAAAACbUFQAAAAAsAlFBQAAAACbUFQAAAAAsAlFBQAAAACbUFQAwP/Xtm1btW3btlTWZbFYNHnyZPP15MmTZbFYdPbs2VJZf0hIiAYPHlwq68rPjBkzVKdOHWVnZ9sth+vRpk2bZLFYtGnTJnuncl0p6t+G1atXy8fHR2fOnCn+pIBrDEUFcI1buHChLBaLObi4uKhy5coaPHiw/v77b3und80aPHiw1X7z8fFR9erV1atXL3322WfFdjC7bds2TZ48WfHx8cUSrzhdq7klJibqxRdf1JNPPiknJ+t/Q2lpaXr11VfVvHlz+fv7y8PDQzfffLNGjhyp33//3U4ZF79p06Zp+fLldlv/1YrYW265pdQK7OIUExOjRx55RCEhIXJ3d1dgYKC6d++urVu32iWfTp06qWbNmoqOjrbL+oHS5GLvBAAUzNSpUxUaGqq0tDT98MMPWrhwobZs2aK9e/fKw8PD3uldk9zd3fXOO+9IklJTU/Xnn3/q66+/Vq9evdS2bVt9+eWX8vPzM9t/++23hV7Htm3bNGXKFA0ePFgBAQEFXi41NVUuLiX7J/hKuR06dCjPAX1pee+993ThwgX169fPavrZs2fVqVMn7dq1S127dtX9998vHx8fHTp0SJ988oneeustZWRk2CXn4jZt2jT16tVL3bt3t3cq142tW7fqrrvukiQNGzZMYWFhio2N1cKFC3X77bdr9uzZeuyxx0o9r4cffljjxo3TlClT5OvrW+rrB0oLRQXgIDp37qzw8HBJOf8wy5cvrxdffFFfffWV+vTpY+fsrk0uLi564IEHrKb973//0/Tp0zVhwgQNHz5cn376qTnPzc2tRPPJzs5WRkaGPDw87F4Iuru7223dCxYs0N13351nHwwePFg///yzli1bpp49e1rNe/755/XMM8+UZprFzjAMpaWlydPT096pXHPS0tLk5uZW5EL333//Va9eveTp6amtW7eqRo0a5ryxY8cqMjJSjz/+uJo0aaIWLVoUV9oF0rNnTz322GNaunSpHnzwwVJdN1Ca6P4EOKjbb79dknT06FGr6QcPHlSvXr1UtmxZeXh4KDw8XF999ZU5f+fOnbJYLFq0aFGemGvWrJHFYtGKFSvMaX///bcefPBBBQUFyd3dXfXq1dN7771ntVxuP+4lS5bohRde0E033SQPDw+1b99eR44csWp7ub78+fVZTk9P16RJk1SzZk25u7urSpUqeuKJJ5Senl6gfXQ5Tz31lDp27KilS5dadanJL4fXX39d9erVk5eXl8qUKaPw8HB99NFHknK6kIwfP16SFBoaana1On78uKSc6yZGjhypDz/8UPXq1ZO7u7tWr15tzrv0mopcZ8+eVZ8+feTn56dy5cpp9OjRSktLM+cfP35cFotFCxcuzLPspTGvllt+78Mff/yh3r17q2zZsvLy8tJtt92mlStXWrUpzHudn2PHjum3335Thw4drKb/+OOPWrlypYYOHZqnoJByiqCXXnrJatqGDRt0++23y9vbWwEBAbrnnnt04MABqza53XyOHDlinrHx9/fXkCFDlJKSYra75ZZb1K5duzzrzc7OVuXKldWrVy+rabNmzVK9evXk4eGhoKAgPfzww/r333+tlg0JCVHXrl21Zs0ahYeHy9PTU/Pnz5fFYlFycrIWLVpkvi+XvhcF+c5J0l9//aXu3bvL29tbgYGBGjNmjM3fjSu50nehMLnnfoY++eQTPfvss6pcubK8vLyUmJiozMxMTZkyRbVq1ZKHh4fKlSunVq1aae3atVfMbf78+YqNjdXMmTOtCgpJ8vT0NPf11KlTzem5XUu3bt2qsWPHqkKFCvL29ta99957xWsgkpKS5O3trdGjR+eZ99dff8nZ2dmqu1NgYKAaNGigL7/88orbADg6zlQADir34LBMmTLmtH379qlly5aqXLmynnrqKXl7e2vJkiXq3r27PvvsM917770KDw9X9erVtWTJEg0aNMgq5qeffqoyZcooMjJSknT69Gnddttt5sFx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U8GY33tTmO9ctWrVtHfvXhmGYRUrv31yueVz2/+3QE9JSdGJEyfUsWNHq+lX+i4U59+LsmXLasiQIRoyZIiSkpLUunVrTZ48+YpFRdeuXbV9+3YtXbo03+5Hx48f1/fff68OHToU2y19b7nlFt1666368MMPddNNNykmJkavv/56vm2PHTum8uXLX/ZGCcD1gO5PgINq27atmjVrplmzZiktLU2BgYFq27at5s+fr1OnTuVp/99bJNatW1f169fXp59+qk8//VQVK1ZU69atzfnOzs7q2bOnPvvsM/NX/SvFK6gaNWrohx9+sHqI2YoVK3TixAmrdn369NHff/+tt99+O0+M1NTUPN1bCmP69On69ttv1bdv3zy/Wl7qn3/+sXrt5uamsLAwGYahzMxMSTIPXovrqdVz5syxep17kNK5c2dJOd2Eypcvr++++86q3ZtvvpknVmFyu+uuu/TTTz9p+/bt5rTk5GS99dZbCgkJKdR1IVcSEREhKefWxv+d3qlTJ73zzjv53iUnIyND48aNkyRVrFhRjRo10qJFi6y2be/evfr222/NB6AVRd++ffXDDz/ovffe09mzZ626Pkk5n8usrCw9//zzeZa9cOFCgT8H3t7eedoW5jt311136eTJk1q2bJk5LSUlRW+99VaB1t++fXu5ublp7ty5eZ4u/9Zbb+nChQvmZ066+nehuP5e/Hc9Pj4+qlmz5lVvlfvwww8rMDBQ48ePz3NdT1pamoYMGSLDMDRx4sQC5VFQuXeRmzVrlsqVK2e1zy61a9cu87MPXK84UwE4sPHjx6t3795auHChHnnkEc2ZM0etWrVS/fr1NXz4cFWvXl2nT5/W9u3b9ddff+nXX3+1Wr5v376aOHGiPDw8NHTo0DwPnpo+fbo2btyo5s2ba/jw4QoLC9O5c+e0e/durVu3TufOnSt0zsOGDdOyZcvUqVMn9enTR0ePHtUHH3yQ597yAwYM0JIlS/TII49o48aNatmypbKysnTw4EEtWbLEvPf/lVy4cEEffPCBpJwDiz///FNfffWVfvvtN7Vr1+6qB2AdO3ZUcHCwWrZsqaCgIB04cEBvvPGGunTpYnbdadKkiSTpmWee0X333SdXV1d169atSL+USzm/aN59993q1KmTtm/frg8++ED333+/GjZsaLYZNmyYpk+frmHDhik8PFzfffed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9JHuuOMOSdKCBQtUt25d/fDDD7rtttv07bffav/+/Vq3bp2CgoLUqFEjPf/883ryySc1efJkubm5lfbmODQPD2npUnsGAAAAgCOy+zUVhw8fVqVKlVS9enX1799fMTExkqRdu3YpMzNTHTp0MNvWqVNHVatW1fbt2yVJ27dvV/369RUUFGS2iYyMVGJiovbt21e6GwIAAADcoOx6pqJ58+ZauHChateurVOnTmnKlCm6/fbbtXfvXsXGxsrNzU0BAQFWywQFBSk2NlaSFBsba1VQ5M7PnXc56enpSk9PN18nJiYW0xYBAAAANx67nqno3LmzevfurQYNGigyMlLffPON4uPjtWTJkhJdb3R0tPz9/c2hSpUqJbo+R5GcLFksOUNysj0CAACA0rJp0yZZLBbFx8fbOxVcB+ze/elSAQEBuvnmm3XkyBEFBwcrIyMjzwf99OnT5jUYwcHBee4Glfs6v+s0ck2YMEEJCQnmcOLEieLdEAAAcEOJjY3VY489purVq8vd3V1VqlRRt27dtH79+mJdT9u2bfX4448Xa0zk+Oeff9SpUydVqlTJfA9HjhxZoB4tK1euVPPmzeXp6akyZcqoe/fuVvP/e7dTi8WiTz75pIS2xD6uqaIiKSlJR48eVcWKFdWkSRO5urpafRkPHTqkmJgYRURESJIiIiK0Z88excXFmW3Wrl0rPz8/hYWFXXY97u7u8vPzsxoAAACK4vjx42rSpIk2bNigmTNnas+ePVq9erXatWunqKioUs/HMAxur18ETk5Ouueee/TVV1/p999/18KFC7Vu3To98sgjV1zus88+04ABAzRkyBD9+uuv2rp1q+6///487RYsWKBTp06Zw38LD0dn16Ji3Lhx2rx5s44fP65t27bp3nvvlbOzs/r16yd/f38NHTpUY8eO1caNG7Vr1y4NGTJEERERuu222yRJHTt2VFhYmAYMGKBff/1Va9as0bPPPquoqCi5u7vbc9MAAMANYsSIEbJYLPrpp5/Us2dP3XzzzapXr57Gjh2rH374wWwXExOje+65Rz4+PvLz81OfPn2selxMnjxZjRo10uLFixUSEiJ/f3/dd999On/+vCRp8ODB2rx5s2bPnm3+2n38+HGzG9OqVavUpEkTubu7a8uWLUpPT9eoUaMUGBgoDw8PtWrVSjt27CjUtlksFs2fP19du3aVl5eX6tatq+3bt+vIkSNq27atvL291aJFCx09etRquS+//FKNGzeWh4eHqlevrilTplgVOq+88orq168vb29vValSRSNGjFBSUpI5f+HChQoICNCaNWtUt25d+fj4qFOnTjp16lSh8i+MMmXK6NFHH1V4eLiqVaum9u3ba8SIEfr+++8vu8yFCxc0evRozZw5U4888ohuvvlmhYWFqU+fPnnaBgQEKDg42Bw8PDxKbFvswa5FxV9//aV+/fqpdu3a6tOnj8qVK6cffvhBFSpUkCS9+uqr6tq1q3r27KnWrVsrODhYn3/+ubm8s7OzVqxYIWdnZ0VEROiBBx7QwIEDNXXqVHttEgAAKGbJyZcf0tIK3jY1tWBtC+PcuXNavXq1oqKi5O3tnWd+7g1nsrOzdc899+jcuXPavHmz1q5dqz/++EN9+/a1an/06FEtX75cK1as0IoVK7R582ZNnz5dkjR79mxFRERo+PDh5q/dl14X+tRTT2n69Ok6cOCAGjRooCeeeEKfffaZFi1apN27d6tmzZqKjIzUuXPnCrWNzz//vAYOHKhffvlFderU0f3336+HH35YEyZM0M6dO2UYhkaOHGm2//777zVw4ECNHj1a+/fv1/z587Vw4UK98MILZhsnJye99tpr2rdvnxYtWqQNGzboiSeesFpvSkqKXnrpJS1evFjfffedYmJiNG7cuCvm6uPjc8XhamcdLnXy5El9/vnnatOmzWXb7N69W3///becnJx06623qmLFiurcubP27t2bp21UVJTKly+vZs2a6b333pNhGAXOxSEYMBISEgxJRkJCgv2S+Pah4h8KKSnJMKScISmpCNtgcwAAwI0qNTXV2L9/v5GamppnXu6/lvyGu+6ybuvldfm2bdpYty1fPv92hfHjjz8akozPP//8iu2+/fZbw9nZ2YiJiTGn7du3z5Bk/PTTT4ZhGMakSZMMLy8vIzEx0Wwzfvx4o3nz5ubrNm3aGKNHj7aKvXHjRkOSsXz5cnNaUlKS4erqanz44YfmtIyMDKNSpUrGjBkzrJb7999/L5u3JOPZZ581X2/fvt2QZLz77rvmtI8//tjw8PAwX7dv396YNm2aVZzFixcbFStWvOx6li5dapQrV858vWDBAkOSceTIEXPanDlzjKCgoMvGMAzDOHz48BWH06dPX3F5wzCM++67z/D09DQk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ottvv12enp5q2rSpfv/9d+3YsUPh4eHy8fFR586ddebMGavteOedd1S3bl15eHioTp06evPNN815uXE///xztWvXTl5eXmrYsKG2b98uSdq0aZOGDBmihISEq56hmTx5sho1aqT33ntPVatWlY+Pj0aMGKGsrCzNmDFDwcHBCgwM1AsvvGC1XHx8vIYNG6YKFSrIz89Pd9xxh3799Vdz/tGjR3XPPfcoKChIPj4+atq0qdWBvCSFhIRo2rRpevDBB+Xr66uqVavqrbfeKtwbXgQuLi5Wn5Py5ctfsX3btm117733qm7duqpRo4ZGjx6tBg0aaMuWLWabZ555RnfddZdmzJihW2+9VTVq1NDdd9+twMDAkt6cy6KoAAAA17bk5MsPaWkFb5uaWrC2xeypp57S9OnTdeDAATVo0EDR0dF6//33NW/ePO3bt09jxozRAw88oM2bN0uSsrOzddNNN2np0qXav3+/Jk6cqKefflpLliyRJI0bN059+vRRp06ddOrUKZ06dUotWrQw1zdp0iQ9++yz2r17t1xcXHT//ffriSee0OzZs/X999/ryJEjmjhxotn+ww8/1MSJE/XCCy/owIEDmjZtmp577jktWrTIajueeeYZjRs3Tr/88otuvvlm9evXTxcuXFCLFi00a9Ys+fn5mfmMGzfusvvj6NGjWrVqlVavXq2PP/5Y7777rrp06aK//vpLmzdv1osvvqhnn31WP/74o7lM7969FRcXp1WrVmnXrl1q3Lix2rdvr3PnzkmSkpKSdNddd2n9+vX6+eef1alTJ3Xr1i1Pd6CXX35Z4eHh+vnnnzVixAg9+uijVmeW/mvatGny8fG54nC1LkeHDx9WpUqVVL16dfXv379QXZQMw9D69et16NAhtW7dWlLO52PlypW6+eabFRkZqcDAQDVv3lzLly8vcNySwPk3AABwbbukC1Eed90lrVx58XVgoJSSkn/bNm2sb30eEpJ/t13DKEqWlzV16lTdeeedkqT09HRNmzZN69atU0REhCSpevXq2rJli+bPn682bdrI1dVVU6ZMMZcPDQ3V9u3btWTJEvXp00c+Pj7y9PRUenq6goOD86xv3LhxZjeZ0aNHq1+/flq/fr1atmwpSRo6dKgWLlxotp80aZJefvll9ejRw1zf/v37NX/+fA0aNMgqbpcuXSRJU6ZMUb169XTkyBHVqVPH6izN1WRnZ+u9996Tr6+vwsLC1K5dOx06dEjffPONnJycVLt2bb344ovauHGjmjdvri1btuinn35SXFyc3N3dJUkvvfSSli9frmXLlumhhx5Sw4YN1bBhQ3Mdzz//vL744gt99dVXGjlypDn9rrvu0ogRIyRJTz75pF599VVt3LhRtWvXzjfXRx55RH369Lni9lSqVOmy85o3b66FCxeqdu3aOnXqlKZMmaLbb79de/fula+v72WXS0hIUOXKlZWeni5nZ2e9+eab5mcoLi5OSUlJmj59uv73v//pxRdf1OrVq9WjRw9t3LhRbXKfGVbKKCoAAABKUHh4uDl+5MgRpaSkmAeIuTIyMnTrrbear+fMmaP33ntPMTExSk1NVUZGhho1alSg9TVo0MAcDwoKkiTVr1/falpcXJwkKTk5WUePHtXQoUM1fPhws82FCxfk7+9/2bgVK1aUlHOAe7ULj/8rJCTE6oA6KChIzs7OcrrkwbmX5vjrr78qKSlJ5cqVs4qTmpqqo0ePSso5UzF58mStXLlSp06d0oULF5SamprnrMCl25BbBOWuJz9ly5ZV2bJlC7V9l+rcubPVups3b65q1appyZIlGjp06GWX8/X11S+//KKkpCStX79eY8eOVfXq1dW2bVtlZ2dLku655x6NGTNGktSoUSNt27ZN8+bNo6gAAADIV1LS5ec5O1u/vsIBopz+0+v7+PEip1QY3t7e5njS/9+WlStXqnLlylbtcn+F/+STTzRu3Di9/PLLioiIkK+vr2bOnGnVHehKXF1dzXGLxZLvtNwD09x83n77bTVv3twqjvN/9m1+cXPjFMalcXJj5Tft0hwrVqyoTfk8YDf3jlPjxo3T2rVr9dJLL6lmzZry9PRUr169lJGRcdV1X2kbpk2bpmnTpl1xe/bv36+qVatesc2l+d588806cuTIFds5OTmpZs2aknIKhgMHDig6Olpt27ZV+fLl5eLiorCwMKtl6tata3XdRWmjqIDJyUnK/THlv393SycAAAD5uOSg3G5ti0lYWJjc3d0VExNz2V+Ut27dqhYtWpjddCSZv8jncnNzU1ZWls35BAUFqVKlSvrjjz/Uv3//Iscprnzy07hxY8XGxsrFxUUhISH5ttm6dasGDx6se++9V1JOIXK8GIpGW7s//VdSUpKOHj2qAQMGFCqP7Oxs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t912mySpY8eOCgsL04ABAzRjxgzFxsbq2WefVVRUlNzd3Ut9m64HXl72DgAAAABHY9cLta/m1VdflZOTk3r27Kn09HRFRkbqzTffNOc7OztrxYoVevTRRxURESFvb28NGjRIU6dOtWPWjsvbW0pOtmcAAAAAOCKLYRiGvZOwt8TERPn7+yshIcFuXaH2vNu72GPWH7q02GMCAADg+lFcx8F2f04FAAAAAMdGUQFTWprUpUvOkJZmjwAAAABwRNf0NRUoXVlZ0jffXBwv/QAAAABwRJypAAAAAGATigoAAAAANqGoAAAAAGATigoAAAAANqGoAAAAAGATigoAAAAANuGWsjB5e0s2PV/d5gAAAABwRJypAAAAAGATigoAAAAANqGogCktTerdO2dIS7NHAAAAADgiigqYsrKkZctyhqwsewQAAACAI6KoAAAAAGATigoAAAAANqGoAAAAAGATigoAAAAANqGoAAAAAGATigoAAAAANnGxdwK4dnh5SUlJF8dLPwAAAAAcEUUFTBaL5O1tzwAAAABwRHR/AgAAAGATigqY0tOlwYNzhvR0ewQAAACAI6KogOnCBWnRopzhwgV7BAAAAIAjoqgAAAAAYBOKCgAAAAA2oagAAAAAYBOKCgAAAAA2oagAAAAAYBOKCgAAAAA24YnaMHl5SXFxF8dLPwAAAAAcEUUFTBaLVKGCPQMAAADAEdH9CQAAAIBNKCpgSk+XoqJyhvR0ewQAAACAI6KogOnCBenNN3OGCxfsEQAAAACOiKICAAAAgE0oKgAAAADYhKICAAAAgE0oKgAAAADYhKICAAAAgE0oKgAAAADYhCdqw+TpKR07dnG89AMAAADAEVFUwOTkJIWE2DMAAAAAHBHdnwAAAADYhKICpowMafz4nCEjwx4BAAAA4IgoKmDKzJReeilnyMy0RwAAAAA4IooKAAAAADahqAAAAABgE4oKAAAAADahqAAAAABgE4oKAAAAADahqAAAAABgkyIVFdWrV9c///yTZ3p8fLyqV69uc1KwD09Pae/enMHT0x4BAAAA4IhcirLQ8ePHlZWVlWd6enq6/v77b5uTgn04OUn16tkzAAAAABxRoYqKr776yhxfs2aN/P39zddZWVlav369QkJCii05AAAAANe+QhUV3bt3lyRZLBYNGjTIap6rq6tCQkL08ssvF1tyKF0Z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\n"
          },
          "metadata": {}
        }
      ],
      "source": [
        "# plot 2 - revenue distribution (only for people who converted)\n",
        "converted_only = df[df['conversion'] == 1]\n",
        "\n",
        "ctrl_rev = converted_only[converted_only['variant'] == 'Control']['revenue']\n",
        "trt_rev  = converted_only[converted_only['variant'] == 'Treatment']['revenue']\n",
        "\n",
        "plt.figure(figsize=(8, 5))\n",
        "plt.hist(ctrl_rev, bins=30, alpha=0.6, color='steelblue', label='Control')\n",
        "plt.hist(trt_rev,  bins=30, alpha=0.6, color='darkorange', label='Treatment')\n",
        "\n",
        "plt.axvline(ctrl_rev.mean(), color='blue', linestyle='--',\n",
        "            linewidth=1.5, label=f'Control mean = {ctrl_rev.mean():.2f}')\n",
        "plt.axvline(trt_rev.mean(),  color='red',  linestyle='--',\n",
        "            linewidth=1.5, label=f'Treatment mean = {trt_rev.mean():.2f}')\n",
        "\n",
        "plt.title('Revenue Distribution (Converted Users Only)')\n",
        "plt.xlabel('Revenue')\n",
        "plt.ylabel('Count')\n",
        "plt.legend()\n",
        "plt.tight_layout()\n",
        "plt.show()"
      ],
      "id": "MZWIPW35DJGe"
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/",
          "height": 507
        },
        "id": "wojGJdN4DJGf",
        "outputId": "82822c77-13a3-4d74-e336-313132f2d151"
      },
      "outputs": [
        {
          "output_type": "display_data",
          "data": {
            "text/plain": [
              "<Figure size 700x500 with 1 Axes>"
            ],
            "image/png": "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vP7660hMTESrVq0QEBCA6dOno1GjRhgwYIB8QRMRERFRnSBrIpuRkYHu3buLx1OmTAEAjBo1CkuXLsU///lP3LhxA+PGjUNhYSG6dOmCzZs3w9XVVa6QiYiIiKiO4Ba1RERERFRnOMwWtURERERENcVEloiIiIgcEhNZIiIiInJITGSJiIiIyCExkSUiIiIih8REloiIiIgcEhNZIiIiInJITGSJiIiIyCExkSUiIiIih8REloiIiIgcEhNZIiIiInJITGSJiIiIyCExkSUiIiIih8REloiIiIgcEhNZIiIiInJITGSJiIiIyCExkSUiIiIih8REloiIiIgcEhNZIiIiInJITGSJiIiIyCExkSUiIiIih8REloiIiIgcEhNZIiIiInJITGSJiIiIyCExkSUiIiIih8REloiIiIgcEhNZIiIiInJITGSJiIiIyCExkSUiIiIih8REloiIiIgcEhNZIiIiInJITGSJiIiIyCExkSUiIiIih8REloiIiIgcEhNZIiIiInJITGSJiIiIyCExkSUiIiIih8REloiIiIgcEhNZIiIiInJITGSJiIiIyCExkSUiIiIih8REloiIiIgcEhNZIiIiInJITGSJiIiIyCE5RCI7d+5cNG/eHK6uroiKisL+/fvlDomIiIiIZFbnE9nVq1djypQpePfdd3HgwAG0bdsWvXv3xsWLF+UOjYiIiIhkVOcT2X//+98YO3YsxowZg5CQECxYsAD16tXD4sWL5Q6NiIiIiGTkJHcAf8VsNiMzMxN6vV48p1Qq0bNnT+zZs6fS15SUlKCkpEQ8Li4uvudx/pXTp08jNzdX1hjut1u3buHMmTNyh0EyCAgIgJubm9xh3Fc6nQ6BgYFyhyEL3t/oYcL7W91UpxPZy5cvw2KxQKvVSs5rtVocO3as0tcYDAa899579yO8Klm0aBGOHDkidxhEdI889thj+Oijj+QOQxa8vxE92Bzh/lanE9ma0Ov1mDJlinhcXFyMpk2byhbPuHHjOGJBD42HdcTiYcX7Gz1MeH+rm+p0IvvII49ApVLBZDJJzptMJvj5+VX6GrVaDbVafT/Cq5LAwMA6PyxPRFQTvL8Rkdzq9GIvFxcXhIeHY/v27eI5q9WK7du3o1OnTjJGRkRERERyq9MjsgAwZcoUjBo1ChEREejQoQM+//xz3LhxA2PGjJE7NCIiIiKSUZ1PZIcOHYpLly5hxowZyM/PR7t27bB58+YKC8CIiIiI6OGiEARBkDuIe6m4uBgajQZFRUXw8PCQOxwiIiIi+gvVyd3q9BxZIiIiIqK7YSJLRERERA6JiSwREREROSQmskRERETkkJjIEhEREZFDYiJLRERERA6JiSwREREROSQmskRERETkkJjIEhEREZFDYiJLRERERA6JiSwREREROSQnuQO41wRBAHBn314iIiIiqttsOZsth/srD3wie+3aNQBA06ZNZY6EiIiIiKrq2rVr0Gg0f9lHIVQl3XVgVqsVf/zxB9zd3aFQKOQOhx5wxcXFaNq0Kc6dOwcPDw+5wyEiqhW8t9H9JAgCrl27hkaNGkGp/OtZsA/8iKxSqUSTJk3kDoMeMh4eHrzZE9EDh/c2ul/+biTWhou9iIiIiMghMZElIiIiIofERJaoFqnVarz77rtQq9Vyh0JEVGt4b6O66oFf7EVEREREDyaOyBIRERGRQ2IiS0REREQOiYkskQPYuXMnFAoFCgsL5Q6FiIiozmAiSw+l/Px8TJ48GYGBgVCr1WjatCn69++P7du319p7dOvWDa+//nqtXY+IHj4KheIvHzNnzrwn7zt69GgMGDDgnly7JpYuXQpPT0+5w6A66IHfEIHoz86ePYvOnTvD09MTn376Kdq0aYPS0lJs2bIFEydOxLFjx+5bLIIgwGKxwMmJ/xSJqKILFy6Iz1evXo0ZM2YgJydHPNegQQPxOe8n9DDiiCw9dCZMmACFQoH9+/dj8ODBePTRRxEaGoopU6Zg7969AIC8vDw8++yzaNCgATw8PBAXFweTySReY+bMmWjXrh1WrFiB5s2bQ6PRYNiwYbh27RqAO6MZu3btwpw5c8SRk7Nnz4pTBH7++WeEh4dDrVbjt99+Q0lJCV599VX4+vrC1dUVXbp0QXp6uiy/HyKqO/z8/MSHRqOBQqEQj48dOwZ3d/cK9xOr1QqDwYCAgAC4ubmhbdu2+P7778VrWiwWxMfHi+2tW7fGnDlzxPaZM2di2bJl+OGHH8T7186dO3H27FkoFAqkpKTgH//4B9zc3BAZGYnjx48jPT0dERERaNCgAfr27YtLly5Jfo6vv/4awcHBcHV1RVBQEObNmye22a67du1adO/eHfXq1UPbtm2xZ88eAHemVo0ZMwZFRUX3fCSaHJBA9BC5cuWKoFAohFmzZt21j8ViEdq1ayd06dJFyMjIEPbu3SuEh4cLXbt2Ffu8++67QoMGDYRBgwYJhw8fFn799VfBz89PmDp1qiAIglBYWCh06tRJGDt2rHDhwgXhwoULQllZmbBjxw4BgBAWFib88ssvwsmTJ4UrV64Ir776qtCoUSNh06ZNgtFoFEaNGiV4eXkJV65cEQRBEF9XUFBwL389RFSHLVmyRNBoNOLx3e4niYmJQlBQkLB582bh1KlTwpIlSwS1Wi3s3LlTEARBMJvNwowZM4T09HTh9OnTwsqVK4V69eoJq1evFgRBEK5duybExcUJffr0Ee9fJSUlwpkzZwQA4rWPHj0qdOzYUQgPDxe6desm/Pbbb8KBAweEli1bCuPHjxfjXLlypeDv7y+sWbNGOH36tLBmzRrB29tbWLp0qSAIguS6GzZsEHJycoQhQ4YIOp1OKC0tFUpKSoTPP/9c8PDwEOO5du3a/fvFU53GRJYeKvv27RMACGvXrr1rn19++UVQqVRCXl6eeM5oNAoAhP379wuCcCeRrVevnlBcXCz2SUhIEKKiosTjrl27Cq+99prk2rb/8axfv148d/36dcHZ2Vn45ptvxHNms1lo1KiR8Mknn0hex0SW6OF1t0S2/P3k9u3bQr169YS0tDTJa+Pj44Xhw4ff9doTJ04UBg8eLB6PGjVKePbZZyV9bAnn119/LZ779ttvBQDC9u3bxXMGg0Fo3bq1eNyiRQth1apVkmt98MEHQqdOne56Xds9Nzs7u9KfnciGE2nooSJUYf+P7OxsNG3aFE2bNhXPhYSEwNPTE9nZ2YiMjAQANG/eHO7u7mIff39/XLx4sUpxREREiM9PnTqF0tJSdO7cWTzn7OyMDh06IDs7u0rXI6KHV/n7ycmTJ3Hz5k306tVL0sdsNqN9+/bi8dy5c7F48WLk5eXh1q1bMJvNaNeuXZXeLywsTHyu1WoBAG3atJGcs90Lb9y4gVOnTiE+Ph5jx44V+5SVlUGj0dz1uv7+/gCAixcvIigoqEpx0cOJiSw9VFq1agWFQlErC7qcnZ0lxwqFAlartUqvrV+/vt3vT0QESO8n169fBwBs3LgRjRs3lvSzbS/73Xff4a233sLs2bPRqVMnuLu749NPP8W+ffuq9H7l730KhaLSc7Z7oS2er776ClFRUZLrqFSqv71uVe+p9PBiIksPFW9vb/Tu3Rtz587Fq6++WiGhLCwsRHBwMM6dO4dz586Jo7JHjx5FYWEhQkJCqvxeLi4usFgsf9uvRYsWcHFxwe7du6HT6QAApaWlSE9PZ/kuIqqWkJAQqNVq5OXloWvXrpX22b17N6KjozFhwgTx3KlTpyR9qnr/+jtarRaNGjXC6dOnMWLEiBpfp7bioQcPE1l66MydOxedO3dGhw4d8P777yMsLAxlZWXYunUr5s+fj6NHj6JNmzYYMWIEPv/8c5SVlWHChAno2rWr5Cu8v9O8eXPs27cPZ8+eRYMGDeDt7V1pv/r16+OVV15BQkICvL290axZM3zyySe4efMm4uPja+vHJqKHgLu7O9566y288cYbsFqt6NKlC4qKirB79254eHhg1KhRaNWqFZYvX44tW7YgICAAK1asQHp6OgICAsTrNG/eHFu2bEFOTg4aNmxYYRpAdbz33nt49dVXodFo0KdPH5SUlCAjIwMFBQWYMmVKla7RvHlzXL9+Hdu3b0fbtm1Rr1491KtXr8Yx0YOD5bfooRMYGIgDBw6ge/fuePPNN/HYY4+hV69e2L59O+bPnw+FQoEffvgBXl5eeOKJJ9CzZ08EBgZi9erV1Xqft956CyqVCiEhIfDx8UFeXt5d+3700UcYPHgwXnjhBTz++OM4efIktmzZAi8vL3t/XCJ6yHzwwQeYPn06DAYDgoOD0adPH2zcuFFMVF9++WUMGjQIQ4cORVRUFK5cuSIZnQWAsWPHonXr1oiIiICPjw92795d43heeuklfP3111iyZAnatGmDrl27YunSpZLE+e9ER0dj/PjxGDp0KHx8fPDJJ5/UOB56sCiEqqx+ISIiIiKqYzgiS0REREQOiYksERERETkkJrJERERE5JCYyBIRERGRQ2IiS0REREQOiYksERERETkkJrJERERE5JCYyBIRERGRQ2IiS0REREQOiYksEdF9lp+fj9deew0tW7aEq6srtFotOnfujPnz5+PmzZtyh0dE5DCc5A6AiOhhcvr0aXTu3Bmenp6YNWsW2rRpA7VajcOHD2PRokVo3LgxnnnmmQqvKy0thbOzswwRExHVXRyRJSK6jyZMmAAnJydkZGQgLi4OwcHBCAwMxLPPPouNGzeif//+AACFQoH58+fjmWeeQf369fHhhx8CAObPn48WLVrAxcUFrVu3xooVK8Rrnz17FgqFAocOHRLPFRYWQqFQYOfOnQCAnTt3QqFQYOPGjQgLC4Orqys6duyII0eO3LffARFRbWEiS0R0n1y5cgW//PILJk6ciPr161faR6FQiM9nzpyJgQMH4vDhw3jxxRexbt06vPbaa3jzzTdx5MgRvPzyyxgzZgx27NhR7VgSEhIwe/ZspKenw8fHB/3790dpaWmNfzYiIjkwkSUiuk9OnjwJQRDQunVryflHHnkEDRo0QIMGDfD222+L55977jmMGTMGgYGBaNasGZKSkjB69GhMmDABjz76KKZMmYJBgwYhKSmp2rG8++676NWrF9q0aYNly5bBZDJh3bp1dv+MRET3ExNZIiKZ7d+/H4cOHUJoaChKSkrE8xEREZJ+2dnZ6Ny5s+Rc586dkZ2dXe337NSpk/jc29sbrVu3rtF1iIjkxMVeRET3ScuWLaFQKJCTkyM5HxgYCABwc3OTnL/b9IO7USrvjE0IgiCe43QBInqQcUSWiOg+adiwIXr16oUvv/wSN27cqPbrg4ODsXv3bsm53bt3IyQkBADg4+MDALhw4YLYXn7hV3l79+4VnxcUFOD48eMIDg6udkxERHLiiCwR0X00b948dO7cGREREZg5cybCwsKgVCqRnp6OY8eOITw8/K6vTUhIQFxcHNq3b4+ePXvip59+wtq1a7Ft2zYAd0Z0O3bsiI8++ggBAQG4ePEipk2bVum13n//fTRs2BBarRb/+te/8Mgjj2DAgAH34kcmIrpnmMgSEd1HLVq0wMGDBzFr1izo9XqcP38earUaISEheOuttzBhwoS7vnbAgAGYM2cOkpKS8NprryEgIABLlixBt27dxD6LFy9GfHw8wsPD0bp1a3zyySd46qmnKlzro48+wmuvvYYTJ06gXbt2+Omnn+Di4nIvfmQiontGIZSfTEVERA+0nTt3onv37igoKICnp6fc4RAR2YVzZImIiIjIITGRJSIiIiKHxKkFREREROSQOCJLRERERA6JiSwREREROSQmskRERETkkJjIEhEREZFDYiJLRERERA6JiSwREREROSQmskRERETkkJjIEhEREZFDYiJLRERERA7p/wPFpG3uba+F8wAAAABJRU5ErkJggg==\n"
          },
          "metadata": {}
        }
      ],
      "source": [
        "# plot 3 - boxplot to see spread of revenue\n",
        "plt.figure(figsize=(7, 5))\n",
        "sns.boxplot(data=converted_only, x='variant', y='revenue',\n",
        "            palette={'Control': 'steelblue', 'Treatment': 'darkorange'})\n",
        "plt.title('Revenue Boxplot by Group')\n",
        "plt.xlabel('Group')\n",
        "plt.ylabel('Revenue')\n",
        "plt.tight_layout()\n",
        "plt.show()"
      ],
      "id": "wojGJdN4DJGf"
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/",
          "height": 512
        },
        "id": "hnhQRuUSDJGg",
        "outputId": "3c1c6197-ed4a-48dd-d2b4-a451946af77b"
      },
      "outputs": [
        {
          "output_type": "display_data",
          "data": {
            "text/plain": [
              "<Figure size 1000x500 with 2 Axes>"
            ],
            "image/png": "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h0///v3x6quv4qmnnkKXLl0QExPjmADqTAwbNgwzZ87E4sWL8ccff+DSSy9FQEAAjhw5go8++ggvvfQSrr322jads63PDRdeeCFWrlyJe++9F127dsWkSZPQo0cPmM1mHD58GO+++y5UKhXi4uJavPbtt9+O119/HVOnTsXu3buRmpqKjz/+GLt27cKyZcscY2xDQ0MxceJErFixAgqFAunp6fjiiy8ajfFtoNFosGnTJkyZMgWDBw/G119/jS+//BLz5s1rdmwzkVtIN9ExUdscPnxY3HbbbSI1NVWoVCoRHBwshg4dKlasWCHq6uocx1ksFrFw4ULRuXNnERAQIJKTk8Wjjz7qdIwQ9VPeX3HFFY2uM2zYsEbT8b/xxhsiLS1NKJVKp6nlmzuHEEIcO3ZMXHvttSIsLExoNBoxaNAg8cUXXzgd09qlchoUFhaKhx56SPTq1UsEBgYKtVot0tLSxOTJk52m7hfi36VymprCvrWfkc1mEw8//LCIiooSQUFBYvTo0eLo0aPNLpWzfft2cfvtt4vw8HCh0+nEpEmTRHl5eaveGxERea7mlsrp3bt3k8ebzWaxZMkS0bt3b6FWq0V4eLjo37+/WLhwodDr9Y7jPvvsM3H22WcLjUYjUlNTxZIlS8Tq1asFAJGVleU4rqioSFxxxRUiODhYAHCU0w3lz2+//eZ0/ebKwClTpgitVtso3lWrVon+/fuLwMBAERwcLM466ywxd+5ccfz4cccxrnhuOJ09e/aIyZMni06dOgmVSiW0Wq04++yzxZw5c8TRo0cbXbO5z764uFhMmzZNREVFCZVKJc4666wmnzNKS0vFNddcI4KCgkR4eLiYOXOm+Pvvv5tcKker1Ypjx46JSy+9VAQFBYnY2Fgxf/58x9J/RB1FIUQ7R5gTEf2jYXH33377DQMGDJA6HCIiInKRqVOn4uOPP26ySzNRR+OYVyIiIiIiIvJ4TF6JiIiIiIjI4zF5JSIiIiIiIo/HMa9ERERERETk8djySkRERERERB6PySsRERERERF5PCavRERERERE5PGYvBIREREREZHHY/JKREREREREHo/JKxEREREREXk8Jq9ERERERETk8Zi8EhERERERkcdj8kpEREREREQej8krEREREREReTwmr0REREREROTxmLwSERERERGRx2PySkRERERERB6PySsRERERERF5PCavRERERERE5PGYvBIREREREZHHY/JKREREREREHo/JKxEREREREXk8Jq9ERERERETk8Zi8EhERERERkcdj8kpEREREREQej8krEREREREReTwmr0REREREROTxmLwSERERERGRx2PySkRERERERB6PySsRERERERF5PCavRERERERE5PGYvBIREREREZHHY/JKREREREREHo/JKxEREREREXk8Jq9ERERERETk8Zi8EhERERERkcdj8kpEREREREQej8krEREREREReTwmr9Rhtm3bBoVCgcrKSqlDISIiIiIiL8PktQMUFRXh3nvvRVpaGtRqNZKTk3HVVVfhu+++kzq0FjHhJCIiIiIiT+AvdQByl52djaFDhyIsLAzPP/88zjrrLFgsFnzzzTe4++67cfDgQalDbJbFYpE6BCIiIiIiIgBseXW7u+66CwqFAr/++iuuueYadOvWDb1798YDDzyAn3/+GQCQm5uLcePGQafTISQkBNdddx2Ki4sd51iwYAH69euHt99+G6mpqQgNDcUNN9yA6upqAMCqVauQkJAAu93udO1x48bh1ltvdfz+6aef4txzz4VGo0FaWhoWLlwIq9Xq2K9QKPDqq69i7Nix0Gq1uO2223DxxRcDAMLDw6FQKDB16lQAgN1ux+LFi9G5c2cEBgaib9+++Pjjj52u/9VXX6Fbt24IDAzExRdfjOzsbJd9rkRERERE5FuYvLpRRUUFNm3ahLvvvhtarbbR/rCwMNjtdowbNw4VFRXYvn07Nm/ejMzMTFx//fVOxx47dgwbN27EF198gS+++ALbt2/Hs88+CwCYOHEiysvLsXXr1kbXnjRpEgDghx9+wOTJk3Hfffdh//79eP3115GRkYGnn37a6ToLFizAhAkT8Ndff2HhwoVYv349AODQoUMoLCzESy+9BABYvHgx1q1bh9deew379u3D7NmzcfPNN2P79u0AgLy8PFx99dW46qqr8Mcff2DGjBl45JFHXPTJEhERERGRzxHkNr/88osAID755JNmj/n222+FUqkUubm5jm379u0TAMSvv/4qhBBi/vz5IigoSFRVVTmOeeihh8TgwYMdv48bN07ceuutjt9ff/11kZCQIGw2mxBCiBEjRohnnnnG6dpvv/22iI+Pd/wOQNx///1Ox2zdulUAECdOnHBsq6urE0FBQeLHH390Onb69OnixhtvFEII8eijj4pevXo57X/44YcbnYuIiIg6RlNlOhGRN2HLqxsJIVo85sCBA0hOTkZycrJjW69evRAWFoYDBw44tqWmpiI4ONjxe3x8PEpKShy/T5o0CevXr4fJZAIAvPvuu7jhhhvg51f/J967dy8WLVoEnU7n+LnttttQWFgIo9HoOM+AAQNajPno0aMwGo0YNWqU0/nWrVuHY8eOOd7X4MGDnV43ZMiQFs9NRETkapw4kYhIHjhhkxt17doVCoXCJZMyBQQEOP2uUCicxrheddVVEELgyy+/xMCBA/HDDz9g6dKljv0GgwELFy7E1Vdf3ejcGo3G8e+mujefymAwAAC+/PJLJCYmOu1Tq9Wte0NEREQdgBMnEhHJB1te3SgiIgKjR4/Gyy+/jJqamkb7Kysr0bNnT+Tl5SEvL8+xff/+/aisrESvXr1afS2NRoOrr74a7777Lt5//310794d5557rmP/ueeei0OHDqFLly6NfhpaZ5uiUqkAADabzbGtV69eUKvVyM3NbXSuhhbknj174tdff3U6V8MEVURERB2FEydy4kQikhGp+y3L3bFjx0RcXJzo1auX+Pjjj8Xhw4fF/v37xUsvvSR69Ogh7Ha76Nevn7jwwgvF7t27xS+//CL69+8vhg0b5jjH/PnzRd++fZ3Ou3TpUpGSkuK0bfPmzUKtVovu3buLJ5980mnfpk2bhL+/v1iwYIH4+++/xf79+8X7778vHnvsMccxAMSGDRucXpefny8UCoXIyMgQJSUlorq6WgghxGOPPSYiIyNFRkaGOHr0qNi9e7dYvny5yMjIEEIIkZOTI1QqlXjwwQfFwYMHxbvvvivi4uI41oaIiDpMeXm5UCgUjeZ8OJnNZhP9+vUTF1xwgfj999/Fzz//3GQ5rNPpxNVXXy3++usvsWPHDhEXFyfmzZsnhBCioqJCqFQqsWXLFqdrn7xtx44dIiQkRGRkZIhjx46Jb7/9VqSmpooFCxY4XgNAxMTEiNWrV4tjx46J7OxssX79egFAHDp0SBQWForKykohhBBPPfWU6NGjh9i0aZM4duyYWLNmjVCr1WLbtm1CCCFyc3OFWq0WDzzwgDh48KB45513RGxsLMthIvJqTF47wPHjx8Xdd98tUlJShEqlEomJiWLs2LFi69atQoj6RG/s2LFCq9WK4OBgMXHiRFFUVOR4fWuTV5vNJuLj4wUAcezYsUZxbNq0SZx//vkiMDBQhISEiEGDBolVq1Y59jeVvAohxKJFi0RcXJxQKBRiypQpQggh7Ha7WLZsmejevbsICAgQ0dHRYvTo0WL79u2O133++eeiS5cuQq1WiwsvvFCsXr2ahSYREXUYTpzIiROJSF4UQrRiViEiIiIiL/PLL7/gvPPOwyeffIIJEyY0eczy5cuxdOlSZGVlOW0PDw/HSy+9hMmTJ2PBggX46KOPsG/fPsf+pUuXYsWKFcjMzAQAfPTRR7jttttQXFwMtVqNYcOGYcCAAXjhhRcAANHR0TAYDFAqlY5z2Gw21NXVoaamBkFBQVAoFHjnnXccy9wB9RM2XXzxxThx4gTCwsIAAPv27UOfPn0azVNhNptxzjnn4JdffsGECRMQHh6O1atXO/Z/+umnGD9+vNO5iIi8CSdsIjpD1bUWnKgxobLGhBOGf/5bY67fZjCh0miGyWKDzS7++bGf9G+B2y5KRpJOQKFQQKFQAIDTv/38/ODv79/oR6lUOv274XgiIqrHiRPJQdiBmiLAUABUFwDGIsCkB8xVgLm6/r+mk/5trgYsBsBurX/tPz8HR/wA4N+yuuG/DT8nl82nltUNP6eba4SITo/JK9FpnDCYkFlchbxyAypOSkwrDSZU1JigrzHDYrO3fKLTsNvtsJ3hOQA0WVCqVCpoNBpoNBqn2n4iIl9w8sSJs2bNapQYnjpxYsOkg2c6ceLRo0dPO3FiW7Q0ceKwYcOafF3Pnj3x2WefOW2T9cSJditw4ihQcQA4cQQw5APV+fXJqqGgPnEVtpbP0wKr9czPoVAoGiW4DeW1Wq2GSqVihTRRM5i8EgGw2uzILTMgs7gKWSXV9f8trsaJGpPUobWa1Wp1mrXyVP7+/o5EVq1WO/7LGmAikrOXX34ZQ4cOxaBBg7Bo0SKcffbZsFqt2Lx5M1599VXs378fZ511FiZNmoRly5bBarXirrvucnT7bYtJkybhyiuvxL59+3DzzTc77XviiSdw5ZVXolOnTrj22mvh5+eHvXv34u+//8ZTTz3V7DlTUlKgUCjwxRdf4PLLL0dgYCCCg4Px4IMPYvbs2bDb7bjgggug1+uxa9cuhISEYMqUKbjjjjvwwgsv4KGHHsKMGTOwe/duZGRktOcj9CyWGqDiIFB+oD5Rbfhv5THA7h1LCwkhYLFYml0KSaFQOJXTJye1RL6OySv5nMoaE479k5xmFlchs7gK+eU1Z9yC6umsVisMBoOju1kDtVrtKBwbfgICAljrS0SykJaWhv/97394+umnMWfOHBQWFiI6Ohr9+/fHq6++CoVCgU8//RT33nsvLrroIvj5+WHMmDFYsWJFm691ySWXICIiAocOHcJNN93ktG/06NH44osvsGjRIixZsgQBAQHo0aMHZsyYcdpzJiYmYuHChXjkkUcwbdo0TJ48GRkZGXjyyScRHR2NxYsXIzMzE2FhYTj33HMxb948AECnTp2wfv16zJ49GytWrMCgQYPwzDPPOC3d4/HsVqD0L6DoF6Dwn5+KgwDkPV2LEAJ1dXWoq6tz2u7n59coodVoNPD35+M8+Q5O2ESyZhcCh4/rsftYKfbln0BWcRUqDJ7VmvrApZ2RqPWsxNnPzw9BQUHQ6XTQ6XRO47GIiIjcojofOP5TfZJa9AtQ/D/AapQ6Kid/j/5L6hAa0Wg00Gq10Ol0CAoK4jAhkjVW1ZDslFXVYXdmKX4/Voo/sspQVesd3Yg8id1ud2ql9ff3dxSMOp2u0cQlREREbWbSA7lbgZzNQO7m+rGq1GYNrbTl5eVQKBQIDAx0lNmBgYEcHkSywuSVvJ7ZasOfORXYnVmK3cdKkVNqaPlF1CZWqxV6vR56vR5A/QQiDYmsVqtlLS8REbXMbq1vVc3ZXP9T9Gv9NnIZIQSMRiOMRiNKS0uhUCgcPam0Wi0CAwM5LIi8GpNX8krZJdWOZPWv3AqYrZ7V7VbuzGYzKioqUFFRAQAIDAx0JLMNaxUSERHBVAVkfg4c+QTI2VK/DA11GCEEampqUFNTA6B+WFBDq2xISAh7UpHXYfJKXsFmt+P3Y6XYeaAI/8ssQ1l1Xcsvog5TW1uL2tpalJaWQqlUIiQkBKGhodBqtUxkiYh8TV0lcOxT4PDH9S2sNs+aa8KX2e12VFdXo7q6GoWFhQgKCkJoaChCQ0M58RN5BX5LyaMdLDiB7/4qwPZ9hdAbzVKHQ61gs9lw4sQJnDhxAv7+/o5CMSgoSOrQiIjIXWrLgaMb6xPW3O+8ZtkaX9fQxbiwsBBarRahoaEICQlhIksei99M8jjHK2rw/V8F+P7v4yioqJE6HDoDVqsV5eXlKC8vR0BAAMLCwhAWFga1Wi11aEREdKbsVuDY58DfbwHZ33D8qpdr6F5cWFgInU6HsLAwBAcHc8In8ihMXskj1Fls2LH/ODbtycO+vBNSh0NuYLFYUFpaitLSUgQFBSE8PBwhISGc7ImIyNtUHAL+egvYvw4wFksdDbmYEMLRtVipVCI0NBRhYWHsQUUegckrSepooR5f78nF1r+Po8bEGltfcXI3pZCQEISHh3OiJyIiT2apAQ59WJ+0Ht8ldTTUQWw2m2OCRpVKhfDwcERERLDimSTD5JU6nNFkxda/C/D1njwcKdRLHQ5JyG63o7KyEpWVlVCr1YiKikJoaCi7KBEReYqyfcCeFcDB9wBztdTRkITMZjOKi4tRWlqK8PBwREZGQqVSSR0W+Rgmr9RhKmtM+OTnLHy+OwdGtrLSKUwmEwoKClBcXIyoqCiEh4ezZpeISApCAFlfA/9bVj9bMNFJ7Ha7Yz6L0NBQREVFITAwUOqwyEcweSW3K6+uw0c/ZeKr/+XCZLFJHQ55OKvViqKiIpSUlCAiIgKRkZFch46IqCNYTfXjWHe/CFQclDoa8gJ6vR56vR5BQUGIiopCcHAwhwCRWzF5JbcpqjTig13HsHlvPiw2u9ThkJex2+0oKytDeXk5wsLCEBUVxVmKiYjcoa4S2PsqsGc5UFMkdTTkhYxGI3Jzc6FWqxEZGYmwsDAOASK3YPJKLpdXZsAHu47h+78LYLMLqcMhLyeEcKwbGxISgujoaHZPIiJyhbpK4Pf/1CetHM9KLmAymXD8+HFH76mIiAiuGUsuxW8TuUxmcRXe33kUOw8UgjkruUNVVRWqqqqg1Wod3ZOIiKiNzNXA7mX13YNNlVJHQzJktVpRUlLimNwpJiaGSSy5BL9FdMYOFlTi/R+O4JcjJWDOSh2hYSF1jUaD2NhYJrFERK1hqQX+WAn89hxQWyZ1NOQDhBCoqKhAZWUloqKiEBUVxe7EdEaYvFK77curwDs7juB/mSwASRp1dXXIyclBcHAw4uLiOCaWiKgpNjOw93Xg18VATaHU0ZAPstvtKCkpQUVFBWJjYxEWFsaJnahdmLxSm1UY6vDmloP47q8CqUMhAgBUV1fDYDAgIiICMTExXGKHiKjBgXeBH+YB1blSR0IEq9WKgoIClJeXIz4+HlqtVuqQyMsweaVWs9kFPv0tG29vP8x1WsnjCCFQXl6OyspKxMbGIjw8nLW6ROS7incD388Cjv8odSREjdTV1SErK4s9p6jNmLxSq/yVW4GXv/4bWSWcjZA8m81mw/Hjx1FRUYG4uDjodDqpQyIi6jjGUmDnPODv1YDgMnXk2Rp6TnFSJ2otfkPotNhFmLxVXV0dsrOzERISgri4OKhUKqlDIiJyH7sV2LMS+GkhZxAmr3LypE4xMTGIiIjgpE7ULCav1CSb3Y5Pf8thF2HyelVVVaiurkZkZCSio6M5HpaI5CdnC7D1PqB8v9SRELWb3W5HUVERysvLERcXh9DQUKlDIg/E5JUaYRdhkhshBMrKyhzjYTnLIRHJQm1FfdJ64B2pIyFyGYvFgry8PFRVVSE+Pp5dickJvw3kUGGowxubD+D7v49LHQqRWzTMcqjX65GYmIiAgACpQyIiap8jnwBb7gKMxVJHQuQWer0eNTU1SEhIQEhIiNThkIdg8koQon4W4bXb2EWYfIPBYMDRo0eRkJDAbklE5F2MJcB3dwOHP5Y6EiK3s1qtyM3NRVhYGOLj4zn0h5i8+rry6jo8/+le7MkqkzoUog5ls9kc3ZISEhJYIBKR5zvwXn034VqW2eRbKisrYTAYkJiYiODgYKnDIQkxefVhvx0twfOf7oXeaJY6FCLJ6PV6GI1GJCYmclkdIvJMhkJgyx3Asc+kjoRIMlarFTk5OQgPD0dcXBwrnX0Uk1cfZLHZsfq7g9jwSxaE1MEQeQCLxYLs7GxERkYiNjaWU/QTkec49jmwaRpQVy51JEQe4cSJE45WWFY6+x4mrz6moLwGizfswZFCvdShEHmc8vJyGAwGJCcnQ6PRSB0OEfkymxnY/hCwZ7nUkRB5nIZK54iICMTFxbHS2YcwefUhW/7Mx8qv/0at2SZ1KEQey2Qy4dixY4iJiUFUVBSX1CGijnfiKPDF9UDJ/6SOhMijVVRUwGAwICkpCUFBQVKHQx2AyasPqDVbseKrv/HdXwVSh0LkFYQQKC4uRnV1NZKSkqBSqaQOiYh8xYF3gS13AmautU7UGmazGZmZmYiLi0NUVJTU4ZCbMXmVuSOFejzzyf9wvMIodShEXsdoNOLo0aNITEzkkjpE5F6WGuC7e4B9GVJHQuSVioqKHBMwcjIn+WLyKlNCCKz/OQsZWw/BYrNLHQ6R17Lb7cjLy0NdXR1iYmLYjZiIXK/iEPDpBKDigNSREHm1qqoqmEwmdOrUCWq1WupwyA2YvMpQZY0J//lsL347Wip1KESyUVpairq6OiQlJbFGl4hcJ2sT8OWNgKlS6kiIZKFh7oqkpCSEhIRIHQ65GKfmkpnskmrMWr2LiSuRG1RXVyMzMxMmk0nqUIhIDn5/AdhwJRNXIhez2+3Izc1FcXExhODCkHLC5FVGdh8rxeyMH1FcWSt1KESy1VCjW13NyVSIqJ2sJmDTVGD7g4DgCgBE7lJaWoq8vDzY7RxCJxdMXmXii905ePy/v8FoskodCpHs2e125OTkoKysTOpQiMjb1BQBHw4H9q2VOhIin1BVVYXMzEyYzWapQyEXYPLq5exC4LVv92PFV3/DZme3CKKOVFRUhOPHj7NLEhG1TtHvwDsDgMKfpY6EyKfU1dUhMzMTRiNX3/B2TF69mMlixcIPfseGX7KkDoXIZ1VUVCAnJwc2G7v+EdFpHPsc+OAiwMA114mkYLVakZWVhcrKSqlDoTPA5NVLWa1W5OfmID0qQOpQiHyewWBAVlYWLBaL1KEQkSf6OwP47GrAyjkpiKQkhEB+fj5KSzmxqbdi8uqFzGYzMjMzUVtbi/7xARjVO1rqkIh8Xl1dHY4dO4baWj6cEtFJfn0O+GYaYOecFESeori4GMXFxVKHQe3A5NXL1NbWOg06F0Lg8h46nJMSKnFkRNTQJYljaogIQgDbHgR+eFjqSIioCaWlpSgqKpI6DGojJq9epKFrotXqXHtrt9sxeWAUOkUEShQZETWw2+3Izs5mAkvky+zW+qVwdr8gdSREdBplZWWceNHLMHn1Enq9Hjk5Oc2uU2W3WXH/JYkIDfTv4MiI6FQNCWxNTY3UoRBRR7PUAp+OB/avkzoSImqFiooKFBQUMIH1EkxevYBer0deXl6L/1MJmwWPXd4ZAUpFB0VGRM1pWAuWCSyRDzEbgPWjgcwvpY6EiNqgsrIS+fn5TGC9AJNXD1dVVYX8/PxWH6+0m/H4lelujIiIWosJLJEPsRiBDVcABT9IHQkRtYNer0dubm6zvRzJMzB59WAGg6FVLa6n0vpZ8MClnd0UFRG1BRNYIh9gqQU2XAnk75A6EiI6A9XV1UxgPRyTVw9VU1ODnJycdndfSNTaMfn8JBdHRUTt0TAG1mAwSB0KEbmatQ7YOBbI2yp1JETkAgaDAdnZ2bDZbFKHQk1g8uqBjEbjGSWuDfrGKnHZWTEuioqIzoQQAjk5OUxgieTEagI2jgNyt0gdCRG5kNFoZALroZi8epi6urrTzircVqO6aTEgNcwl5yKiM8MElkhGbGbgswlAzrdSR0JEblBbW4vs7Gx2IfYwTF49iMlkQlZWlktreYTdjkkDItA5Kshl5ySi9mMCSyQDNgvw2bVA1tdSR0JEblRbW9uu+WfIfZi8egiz2ezyxLWB3WbDvcMTEK4NcPm5iajtmMASeTEhgG+mAZmfSx0JEXWA6upqHD9+XOow6B9MXj2AxWJBVlYWrFar264hbBbMG5MKFdeAJfIIQgjk5ubCZDJJHQoRtcX2h4AD70odBRF1oBMnTqCkpETqMAhMXiVntVqRlZUFi8Xi9mv5cQ1YIo/SsIyOOyuuiMiFfn8B2P2C1FEQkQRKSkpQWVkpdRg+j8mrhGw2G7KysmA2mzvsmkF+Fjw0Jq3DrkdEp2c2m7mmHJEX0Ov1qKjzlzoMIpJQQUEBh/xIjMmrRIQQyMvLk6TLYFygDbdekNzh1yWiphmNRo6nIfJgNTU1yM/Px/GwESge/qHU4RCRRBqG/NTV1Ukdis9i8iqR4uJiSWtuekf74aq+sZJdn4icVVZWorS0VOowiOgUJpMJubm5jtlGS9U9kT/6ewilWuLIiEgKdrsd2dnZHTLkjxpj8iqByspKlJWVSR0GLk4Pwnlp4VKHQUT/KC4uhl6vlzoMIvqH1WpFTk5Oo5UAKhGNnNE7YdNESxQZEUmpuXsDuR+T1w5WW1uLgoICqcMAAAhhx/XnhiM9Rit1KET0j/z8fNTW1kodBpHPs9vtyM3NbXZeCoNNg6wRW2AN7d7BkRGRJ6irq3PqlUEdg8lrB7JarR73JbfbbLjnonhE6bgGLJEnaFgDlt2RiKR1/PhxGI3G0x5TZ/XDsaHrYYof1kFREZEnqamp8ZhGKV/B5LWDNEzQ5IkPpHabBY+MSYXGn18HIk/Q0B2JMxATSaOioqLVS2JYbAKZ/V6GMX2Se4MiIo/EOSs6FrOVDlJUVISamhqpw2iWwla/BqxC6kCICEB9d6S8vDyP6qlB5Atqa2tRWFjYptfY7AJZXR9F1dmPuikqIvJkxcXFLfbUINdg8toBTpw4gfLycqnDaJFGYcbDl3ENWCJPUV1djeLiYqnDIPIZNput3ZVGQgjkxt+E8vNedkNkROTp8vLyOIFTB2Dy6ma1tbVetX5jtMaG2y7qJHUYRPSPsrIyVFVVSR0GkU84fvx4sxM0tVZh6EUoungDBPsyEfkUi8XC8a8dgMmrG3niBE2t0SNSgfHnxkkdBhH9o6CgwCPHyxPJSUVFhcuWqipTdUH+6G0QykCXnI+IvENVVZVX9Lb0Zkxe3UQIgdzcXK994LwoVYPzu0RIHQYRob4rY0FBgddVhBF5i7q6ujaPc22JHhHIHv0DbIGsDCbyJUVFRVzyzo38pQ5AroqKirx64LYQAhP7hqHcYMKhImknmqrI/hvZO9ejuvAYTNUV6HfjY4jpOcSxv3j/j8j/7WtUHT8KS201zrtzOULiTz92t2DPFuzbsMxpm59/AEY+scHxe/bOT5C1az0AoPMF1yB16NWOfZV5h3Dgi1cw+PYX4adUuuBdEp2ewWBARUUFIiMjpQ6FSFbsdrvbJkersamRdcm3SPnpJgRU/O3y8xOR52lYYSQ9PR1KPiO6HFte3aCmpkYWXQbsdhvuuCAeMSEqSeOwmesQHJeGHlfc0ez+sE690PXSqW06r786CMMeetvxc+EDqx37qouycHTruzh74lycfe1DOPrdO6guzgZQvzbugc9fRq+xdzNxpQ5VVFSEuro6qcMgkpXjx4/DZDK57fx1VgUyz/sv6hJHue0aRORZzGazV815403Y8upidrtdVoO17TYLHr40BY99egx1FmnWnIzuNgDR3QY0uz+h3yUAgNoTbZyVVaGAOji8yV01ZfkIjk1FZFpfAIAuNhU1pfXbsnetR3hqb4Qmdmvb9YjOkBAC+fn5SEtLg58f6x6JztSJEydavZ7rmbDYBDLPXooU7YvQHl7d8gs83I5jwPPbgN0FQGEVsGEqML7Pv/sXfAP89w8grxJQ+QP9k4CnxwCDU5o/54JvgIWbnbd1jwYOPvzv7w98BmT8BmhVwLNXAJPO/XffR3uBdb8Dn08/8/dH5Ap6vR46nQ7h4U0/a1L7MHl1saKiojOeqdDj2Mx44sp0PLbhCOQ04s5mrsWOF6ZBCIGQhHR0HTkZupj6klUXm4qa8gLUVpYAAIzlBdDFpsBYUYjje7bgvDuWSRg5+bK6ujoUFxcjPj5e6lCIvJrJZHL5ONfTsdsFstMeQFJQEkL/WNRh13WHGjPQNwG4dRBw9drG+7tFAysnAGmRQK0FWLoDuPQN4OgjQLSu+fP2jgW2zPz3d/+TOjd9vg94bw/w7e3AkTLg1g+A0d2BKC2grwUe+9r5tUSeoLCwEEFBQVCr1VKHIhtMXl2opqYGFRUVUofhFmqY8egV6Xjmy2NSh+IS2shE9B5/H3SxnWGtq0H2rk/w6xsP4fx7XoEmNAq66GR0HTkZu9c+DgDoOmoKdNHJ+D3jMXS7dBrKjv4Px7a+Bz8/f3S//HZEpPZp4YpErlNeXo7g4GDodKd5CiSiZtntduTm5sJu79geRUII5MVOhGVoMqJ23dah13aly3rW/zTnpnOdf39xLPDWr8CfhcCIrs2/zl8JxIU0ve9ACTA8HRiQXP9z/6dAVnl98jr3S+DO84FObOAiD9Nwr0lPT2ePKRfhp+gidrsd+fn5UofhVpEqK+4Yfpo+P14krFNPJPQbgZD4NER0Pgv9bnwMAdpQ5P/+teOY5IGX44L7XscF972O5IGXo2DPd/BXByI0uQf2f7oC/W58DN3HzMBfHz0Hu9U7Z5Um75Wfnw+r1Sp1GEReqaioyK3jXFu8vu48FI74wifWgjVbgVU/A6Ga+tba0zlSCiQsAtKeASa9C+Se+Hdf3wTg9zzghBHYnV/fotslCtiZBfwvH5h1gXvfB1F7mUwmFBUVSR2GbDB5dZGioiKvXRanLbqGA1f3l193RT+lP0Li02CsaLoLmblGj8xt76HH5XdAn38YQZEJ0EYmIiLtbNhtVtSUy2ecM3kHq9XKySCI2sFoNHpEL6ly/xTkjfkBdn959qD4Yj+gmwdoHq3vNrz59vpW0uYM7gRk3ABsmgG8eg2QVQFc+DJQ/c8cdaO7AzefCwx8CZj6X2DtDfVjX+9cD7x2LfDqj0D3JcDQlcA+5gnkYSoqKlBdXS11GLLA5NUFGpaw8BUXpKhxYTd5Ldch7DZUF+dArWu6z9GhTW8iZch4aEKjIOw2CJvN6bWig7ueEQH1i6GfOHGi5QOJCEB9t11PqvSpEqHIvnQHbNokqUNxuYvTgT8eAH68BxjTA7jubaDkNM/ul/UEJvYFzk6oT1S/mgFU1gEf7v33mAWjgaOPAn89CEw4C1j8PTCyKxDgBzz1HbDzbmDGIGDy++5/f0Rtdfz48Q4fqiBHTF7PkM1mk9Xswq0hhMDVZ4WiR3zH1BZbTbWoKsxEVWEmgPpZhasKMx2TKVmM1agqzIShNBcAYCzLR1VhJkzV/z7U/7X+BRzZnOH4/djW91F29H8wVhSh6vhR/LX+BdRVliCx/+hG1y8/ugc1ZQVIHnQFACA0sRtqyvJRevh35P++CQo/JbRRie56+0SnVVhYKL9J4ojcpLy83OOWmzLaApA5/GuYI8+ROhSX0qrru/WelwK8dV39eNa3fm3968MCgW5RwNFmVh48WAK88z/gyTHAtmPARZ3rJ4O6ri/wv4J/W2yJPIXFYkFxcRtXxqBGOGHTGSouLvaJ7sKnstttmDk0Fks2W1Ckd++4oarjR/D7mnmO3w9tehMAkNBvBPpcPRslh37Bvg3LHPv//Og5AEDa8BvR5ZJJAIA6fSkUin/raix1Buz/dAVMhhMICNQhJL4LBt32PHQxnZyubbOYcODL13D2dQ9D8c9Ae01oFHpcMRP7Ni6DnzIAfSbMhjKAs8iRNBrG26elpUkdCpFHM5vNKCkpkTqMJpmsQObgt5H698PQ5H4pdThuYRf177O1DCbgWDlwS3DjfUIAMz8GXrwK0KkBmwAaVvNr+K9NTssjkGyUl5cjLCwMgYGBUofitRRCCP7v3U4GgwHZ2dlShyEtpQpPfJaJGrOt5WOpSQ9c2hmJWnYjoTOTlJSEsLAwqcMg8lg5OTkeP+bMz0+BTlkroTv4mtShnJbBBBwtq//3OUvrZxO+OB2ICAIig4CnvwPG9gbig4EyI/DyrvplbnbfD/SOq3/diNeACX2Ae/6ZaOnBz4GregEp4cDxKmD+N8Afx4H9DzVeXueNn4FvDgEfT6n//ddcYNQq4JvbgK8PAh//Cex7yD3v/e/Rf7nnxOQzNBoN0tPToVDIf8I2d2DLazv5YnfhJtnM+L8r0vB/G4+wlpNIQkVFRQgODoZSqWz5YCIfU1VV5fGJK1C/FmxOyt1I1CYjbPdjUofTrN/zgItPyq8f+Kz+v1MGAK9dU9+ld+3vQFkNEKkFBiYDP9z1b+IK1LeqltX8+3u+HrjxXaC8pj5ZvaAz8PO9jRPX4ur65PjHe/7dNqgTMOci4Iq3gBhd/WRORJ6qrq4O5eXliIqKkjoUr8SW13YqKCjgRCknOWHxx1NfyGMN2I7GlldylcjISMTHy282cKIzYbPZcOTIEa9bWirWuAfRP0yWOgw6BVteyRUUCgW6du0KlUoldShehxM2tYPRaGTieorwACvuuSRV6jCIfJonTkZDJLWSkhKvS1wBoDjoHBwf9Q2Egr0piORGCMG1X9uJyWs78MvWtM6hAtcPamEFciJyq+PHj4Mdaojq1dbWory8melqvUCFXwJyx+yEXRUqdShE5GJVVVUwGAxSh+F1mLy2kV6vh9FolDoMjzU4SYWLe7IPP5FUjEYjKisrpQ6DSHKetqZre1XbdcgeuQ1WXWepQyEiFyssLGSFcxsxeW0Du93OVtcWCCEwtlcw+iQ2Mbc9EXWI4uJiLoROPq+iogK1tbVSh+ESRps/Mod9BnPMeVKHQkQuZDKZUFZWJnUYXoXJaxuUlZX55JqubWW32zF9SAwSwjVSh0Lkk6xWK0pLS6UOg0gyFosFxcXFUofhUmYrkDngTdSmTJA6FCJyodLSUuYXbcDktZUsFgtrRtrAbrPiwRFJ0Km5GhORFFjZRr6stLRUlr0PrDaBrJ5PorrXfVKHQkQuwp6dbcPktZVKSkpkWRC6k7BZ8PgVnaHkIsxEHU4IIbuWJ6LWMJvNsl4RwC4EcpJn4MTA/0gdChG5iF6v52oBrcTktRVMJpOsC0J38hdm/N+V6VKHQeSTKisrZTPmj6i1SktLfWIClIKI0SgZ9r7UYRCRi3C4T+sweW0Ftl6cmRB/C2aNTJU6DCKfVFhYKHUIRB1G7q2upyrR9EHBpVsgFAFSh0JEZ4itr63D5LUFRqMRVVVVUofh9VKCBW46L1HqMIh8jtFoRHV1tdRhEHWIkpISqUPocCcUsfVrwaojpQ6FiM4QW19bxuS1BWx1dZ0BCQEY2Sta6jCIfA4LQ/IFJpPJZ9c4rrYHIWvk97CGdpM6FCI6A2x9bRmT19MwGAyoqamROgzZEELgip469E0OlToUIp9iNBp5LyPZ88VW15PVWv2QOfQTmOIukjoUIjoDvn4vawmT12Zwpk73sNvtmDo4CskRgVKHQuRT2PpKcmYymaDX66UOQ3Jmm0DmOa/AmHaD1KEQUTtVVVWx9fU0mLw2w2AwcJZON7HbrJh9SSKCNVwDlqij8J5GcsaWin/Z7AJZ3f4PVWc9JHUoRNROvKc1j8lrM8rKyqQOQda4BixRx+N9jeSorq6Ora6nEEIgN2EyKs5bLnUoRNQObH1tHpPXJtTV1XF8WAdQ2s144iquAUvUUfR6PUwmk9RhELkUWyiadzz0YhRf/LHUYRBRO/De1jQmr01g60TH0SktmD2qs9RhEPkM3t9ITmpra7mcXQtKVd2RP3orhJJzTRB5k6qqKg73aQKT11NYrVZ2P+pgSTo7bhmSJHUYRD6hsrISFotF6jCIXIItE61TiSjkjN4BW2Cs1KEQURvwHtcYk9dTVFRUQAghdRg+p1+cEmP6xEgdBpHsCSFQXl4udRhEZ8xkMqG6ulrqMLyGwaZB1iWbYQnrLXUoRNRK1dXVHPt6CiavJ7Hb7Xyok9Do7lqcmxImdRhEsldRUQGbzSZ1GERnhOV129VZFcg8/wOYEi6ROhQiaiXe65wxeT2JXq/nA52E7HY7bhkYidSoIKlDIZI1VtSRt7PZbKisrJQ6DK9ksQlk9l2Omi6TpQ6FiFqB+YkzJq8n4cOc9Ow2K2YNT0BYYIDUoRDJWnl5Oex2u9RhELVLZWUlv79nwGYXyO4yF/q+j0kdChG1wG63cz6ekzB5/YfBYGCfcg8hbBY8dnkqApRcA5bIXWw2G06cOCF1GETtUlFRIXUIXk8Igby4G1B+/utSh0JELeA9719MXv/BVlfP4mc34/EruQYskTuxMCRvZDAYuF6xCxUGn4+iSz6FACuMiTxVXV0dl835B5NXcMZCT6X1s+DB0WlSh0EkWyaTiYUheR1WurheWUAa8sfsgN2fc04QeSre++oxeQVbXT1ZfJANU4cmSx0GkWxx0hvyJhaLBVVVVVKHIUt6EYacS3+ALShB6lCIqAmcuKmezyevHPfl+c6K8cMVZ3NhdSJ3qKys5NrW5DVY2eJeNTYVMi/eBEtEP6lDIaJTcOKmej6fvOr1ej64eYERXYMwsHO41GEQyY7NZuOwCfIarGx2P5NVgWPnvYO6pDFSh0JEp2DXYSavrMHwEsJux039w5EWzfE4RK7G1izyBjU1NTCbzVKH4ROsNoHMs/4DQ/cZUodCRCfhxE0+nrxarVbU1NRIHQa1kt1mw73DEhCh5RqwRK5UXV3NcTTk8djq2rHsdoGczvej8txFUodCRCfx9dZXn05e2erqfew2Cx4dkwqNv09/dYlcSgjB+yF5NJvNxu+oBIQQyI+egLIL1kgdChH9w9cnbvLpDIAFoXfys5vxf1dyCR0iV2KrFnkyzk8hrSLtABSO/ApCoZQ6FCKf5+sTN/ls8mqxWGA0GqUOg9opUGHB3DFMYIlcpba2FiaTSeowiJrE5XGkV65MRt7oH2BXhUgdCpHP8+UKZ59NXn25xkIuYgNtmH4h14AlchVO3ESeyGazcX4KD1ElgpE9cjusuhSpQyHyabW1tbBarVKHIQkmr+TVekX5YWw/rgFL5Apc85U8kcFg4PfSgxht/si66AuYowZIHQqRT/PVHik+mbyazWafn2ZaToanBeG8dK4BS3SmLBYLW7jI4/jqA5onM9mAzEEZqO00VupQiHyWr67R7pPJK1td5UUIO64/JxxdY7VSh0Lk9dh1mDyJEMJnH9A8ndUmkNX7GRh63i11KEQ+yWAwwG63Sx1Gh2PySrJgt9lw14XxiNKppA6FyKtVV1eziyZ5jJqaGp98OPMWdrtATqc7cGLAEqlDIfI5QggYDAapw+hwPpe8mkwm1NXVSR0GuYHdZsEjY1KgCfC5rzWRy9hsNt4jyWOwy7DnEwAKIi9HyUXvSB0Kkc/xxZ4pPveUz1ZXeVPYzHjiynQopA6EyIv5Yk0ueSZffDDzViWBfXF81LcQigCpQyHyGb7YW4rJK8mOGmY8cnm61GEQeS0mr+QJamtrYbFYpA6D2qDCLx65Y36AXcVJFIk6gtVq9blJaH0qeTWbzTCZTFKHQR0gSm3FzOFch46oPYxGI8cZkuTYZdg7Vdu1yBq1FdbgNKlDIfIJvnav9Knk1Wg0Sh0CdaBu4cCEc+OkDoPI6wghuGQOSY5dhr1XrVWJzAs/gzlmiNShEMmer90rfSp55cOY77kwVYMLukZKHQaR12HXYZKS2WzmxGFezmwTODbgDRg7T5Q6FCJZM5lMMJvNUofRYZi8kqwJIXDN2aHoEa+TOhQir8LklaTka93g5MpmE8juPh/VfR6QOhQiWfOle6bPJK8Wi8WnaiXoX3a7DTOHxiI2hGvAErWWr9XkkmfxtW5wcmYXAjmJ01AxeKnUoRDJli/dM30meWWrq2+z26yYe2kKglQ+85UnOmNsfSUpCCF8bvZMX3A8bCSKh38gdRhEslRTU+MzEy36zJM8k1eCzYzHr0iHkovAErUKk1eSQl1dnc88hPmaUnUv5F/6PYRSLXUoRLLjKxPTMnkln6KCGY9yDViiVqmpqfG5xc9Jemx1lbdKRTRyRv8Au5qTKRK5EpNXGeF4VzpZuMqKuy7mGrBELbHZbEwkqMP5ygOYLzPYApE58ntYQ7tLHQqRbPjKvdMnkldf+WNS66WHARMHJkgdBpHHY9dh6misMPENdVY/HBu6Hqb4YVKHQiQLRqPRJ3pL+UTyyi7D1JQhySoM685uS0Snw/sndSSbzQaTySR1GNRBLDaBzH4vw5g+SepQiLye3W73ifsnk1fyWUIIjO8Tit6JwVKHQuSx6urqpA6BfAh7Svkem10gq+ujqDr7UalDIfJ6vnAPlX3yarVafaIWgtrHbrdhxpAYxIdqpA6FyCPZbDbOGUAdhl2GfZMQArnxN6H8vJelDoXIqzF5lQG2ulJL7DYrHhyVBK1KKXUoRB6JCQV1FF948KLmFYZehKKLN0CAa9oRtYcvlNeyT15ZEFKr2Cx4/Mo0rgFL1ARfKAxJekIIftcIZaouyB+9DUIZKHUoRF7HZDLJfp1s2SevHK9FrRUgzHjsyi5Sh0HkcXgfpY5gNpths9mkDoM8gB4RyB79A2yBcVKHQuR15F5mM3klOkmovwX3jkiVOgwij8LWMOoI7ClFJ6uxqZF1ybewRPSROhQiryL3MlvWyavVamUtLrVZaojADYMTpQ6DyGNw0ibqCExe6VR1VgUyz/sv6hJHSR0Kkddg8urF2OpK7TUoMQCX9IySOgwij8FZ28nd5P7ARe1jsQlknb0UNd1ulToUIq8g93uprJNXPmxRewkhcFWvYJydFCJ1KEQegfdTcichBL9j1CybXSA77QHo+z0hdShEHk/ukzbJOnllyyudCbvdjmnnRSMpnDMeEvF+Su5ktVohhJA6DPJgQgjkxU5E2dA3pA6FyONZLBapQ3AbWSevrMWlM2W3WfHAiEQEa/ylDoVIUryfkjtxTDW1VpHuPBSO+IJrwRKdhpzvqUxeiVogbBb83xWdoVSwoCTfZTKZ2DJGbiPnBy1yvXL/FOSN+QF2f53UoRB5JLa8eiGbzcaZhsll/O1mPH5VutRhEEnGbrfLujAkafG7RW1VJUKRfekO2LRJUodC5HHkXCEo2+RVzn80kkaw0oL7R3aWOgwiybA3C7kLy2xqD6MtAJnDv4Y58hypQyHyKHK+p8o2eeVDFrlDcrAdk4ZwDVjyTXIuDEla/G5Re5msQObgt1HX6QqpQyHyGHLuzSLb5JUFIblL//gAjOodLXUYRB3OarVKHQLJFMtsOhNWm0Bm7yUw9JgpdShEHkHO91Qmr0RtJITA5T10OCclVOpQiDoUk1dyB7vdzu8WnTG7XSAn9V5UnvuU1KEQSc5ms8l2rVcmr0TtYLfbMXlgFDpFcA1Y8h1MMMgd5Ny9jTqWEAL50eNQeuFaqUMhkpxccyEmr0TtZLdZcf8liQgN5Bqw5BuYvJI7sLwmVysOOhfHR26CUCilDoVIMnKtGJRt8splcqgjCJsFj13eGQFKrgFL8ifXgpCkxeSV3KFCmYi8MTthV3GID/kmud5bZZm82u12CCGkDoN8hNJuxuNXcg1Ykj+bzcZ7K7kcK0XIXarsOmSP3Aarjsvcke9h8upF2OpKHU3rZ8EDl7JwJHkTQvD+Si4n1wcs8gxGmz8yh30Gc8x5UodC1KHkWjHI5JXIRRK1dkw+P0nqMIjciuNeydXk+oBFnsNsBTIHvInalAlSh0LUYeRaMcjklciF+sYqcdlZMVKHQeQ2TF7J1VhmU0ew2gSyej6J6l73SR0KUYeQa3nN5JXIxUZ102JAapjUYRC5hVwLQ5IOy2zqKHYhkJM8AycG/kfqUIjcTq5zVDB5JXIxYbdj0oAIdI4KkjoUIpdj8kquZrfbpQ6BfExBxGiUDHtf6jCI3Equ91Ymr0RuYLfZcO/wBIRrA6QOhcilmLySK3F1AJJKiaYPCi7dAqFgOU3yJISQ5f2VySuRmwibBfPGpELFNWBJRpi8kivJtWWAvMMJRSxyx+yEXRUudShEbiHHeyyTVyI38uMasCQznBmWXInlNUmt2h6ErFHbYA3pInUoRC7H5NVLsDAkTxLkZ8FDY9KkDoPIJeTYBYmkw/KaPEGt1Q+ZF2yEKfYCqUMhcikmr16ChSF5mrhAG269IFnqMIjOGJNXciV+n8hTmG0Cmee+BmPn66UOhchl5HiPZfJK1EF6R/vhqr6xUodBROQx5NgqQN7LZhfI6v44qs56SOpQiFxCjvdYJq9EHeji9CCcl8aJIYiIAHm2CpB3E0IgN2EyKs5bLnUoRGeMyauXkOMfiuRBCDuuPzcc6TFaqUMhahcmG+RK/D6RpzoeejGKL/5Y6jCIzogccyJZJq8KBZcmIc9lt9lwz0XxiNJxbTki8m1yfLAi+ShVdUf+6K0QykCpQyFqFzneY5m8EknAbrPgkTGp0PjL8n9BIqJWYcsrebpKRCFn9A7YAjlnBXkfJq9egskreQOFjWvAEpFvk+ODFcmPwaZB1iWbYQnrLXUoRG0ixwpCWSavRN5CozAjOYSVLeQ95FgQknRY2Uzeos6qQOb5H0gdBlGbyLGCUJbJKwtD8iZ2zo5NRD6K5TV5E4uNlXfkXeR4j2XySkRERJLw85PlYwgRkUeQ4z1Wfu8ITF6JiIi8gRwfrIiIPIUc77Hye0dg8kpE5C4c80quxPKaiMh9mLwSERERuYgcH6yIiDyFHO+x8ntHYE0uERGRN5DjgxURkaeQ4z1Wfu8ITF6JiNxFjgUhSYffJyIi95HjPVZ+7whMXomI3EWpVEodAskIy2siIveR4z2WySsREbWav7+/1CGQjMixVYCIyFPIscJZlqUGk1ciIveQY0FI0mHySkTkPnLMiWRZarAwJCJyD7a8kiuxvCYich853mPl947AhysiInfh/ZVcTY4PV0REUlMoFGx59RYBAQFSh0BEJEvsNkyuJseHKyIiqcm1YlCW74rJKxGRe7DllVxNrg9YRERSkuu9VZbvig9XRETuwZZXcjVWOBMRuZ5cy2tZJq8sCImI3IOVg+RqKpVK6hCIiGRHrvmQLJNXpVIp26ZyIiIpybUml6Qj1wcsIiIpyfXeKtsMj60DRESupVQqObkOuRxbXomIXI/Jq5eR6x+MiEgqrBQkd2B5TUTkenK9tzJ5JSKiVmGXYXIHtrwSEbmeXHMh2SavbCEgInIt3lfJHeT6gEVEJCW53ltlm7zK9Q9GRCQV3lfJHRQKBb9bREQuJtf7KpNXIiJqFbVaLXUIJFMss4mIXCcgIEC2EyzKNnll9zYiItdi8kruwnGvRESuI+d7qmyTV9biEhG5FpNXcheW2UREriPn8lq2yau/v79sm8uJiDqaUqlkjxZyGzm3EhARdTQ531Nlm7wqFApoNBqpwyAikgU5F4QkPba8EhG5jpzLbNkmrwCYvBIRuYicuyCR9OT8oEVE1NHkXGYzeSUiohbJuSAk6cl5Zkwioo4m594ssk5e+bBFROQarAwkd1IoFAgMDJQ6DCIir6fRaODnJ98UT77vDHzYIiJyFd5Pyd2YvBIRnTm530tlnbz6+/tzdkwiojPk7+8v6y5I5BmCgoKkDoGIyOvJ/V4q6+QVkH/tAxGRu7HVlToCy2siojMn93up7JNXPnQREZ0Z3kepI6hUKiiVSqnDICLyWn5+frKf80f2yavcm86JiNyNySt1FJbZRETtFxgYKPuZ22WfvMq96ZyIyN2YvFJHYZlNRNR+vlABKPvklRONEBG1n1KplH0XJPIcTF6JiNrPF+6hsk9eAd+ohSAicgetViv7LkjkOVheExG1ny/cQ30iefWFWggiInfQ6XRSh0A+RKlUQqVSSR0GEZHXCQgI8IklQpm8EhFRs7RardQhkI9hmU1E1Ha+0OoK+FDy6ufnE2+ViMhlAgICON6VOpyvPIAREbmSr1T8+URG5+fnx9YDIqI24n2TpOArD2BERK7kKxV/PpG8AkBwcLDUIRAReRWOdyUpaDQaThJGRNQGCoXCZ5a185nklQ9hRERtw5ZXkgJ7SxERtY0vDZH0jXcJQKVScewWEVErqdVqrpFNkmFvKSKi1gsJCZE6hA7jM8krwMKQiKi12PJFUmJvKSKi1mPyKlMsDImIWof3S5KSWq3meq9ERK3ga/dLn0petVqtz/QHJyI6E2x5JamxtxQRUct8qdUV8LHkVaFQsDWBiKgFGo0GSqVS6jDIx7G8JiJqma9V9PlU8gqwMCQiagnvk+QJ2FuKiOj0/P39fW5tbJ8rFXytdoKIqK14nyRP4Ofnx4oUIqLTCA4O9rl1sX0ueQ0ICPCZRXyJiNoqICAAQUFBUodBBMD3xnIREbWFL94jfS55BdgljoioOaGhoT5Xi0ueyxdbFYiIWsPPz88nJ1f0yeSVXeKIiJoWFhYmdQhEDkql0icfzoiIWqLT6XxyXgDfe8cAgoKC4O/vL3UYREQeRa1Wc1gFeRxf7BZHRNQSX22M88nkVaFQsHWBiOgUvC+SJ2LySkTUGJNXH8OHNCIiZ6GhoVKHQNSIv78/uw4TEZ3El3uR+mzyqtFofG5dJCKi5gQFBUGlUkkdBlGTwsPDpQ6BiMhj+HIjnM8mrwALQyKiBr5cEJLnCwkJgVKplDoMIiLJ+fn5+XRPKZ9OXrkkBBFR/TwAvlwQkufz8/NjBQsREerzF1+uzPPp5FWpVPKBjYh8nk6n8+mCkLwDe0sREQERERFShyApn05eARaGRERs0SJvoNFoEBQUJHUYRESS4Zw9TF6h1Wo5SQkR+Sw/Pz+fnW6fvA8rnInIl/l6qyvA5BUAWx2IyHeFhITAz49FAXkHXx/rRUS+i2P/6/GJBazJJSLfxfsfeRM+vBGRrwoLC2NlM5i8AgACAgKg0+mkDoOIqEMFBgZCq9VKHQZRm7DChYh8EbsM12Py+g8WhkTka6KioqQOgajNOHETEfmawMBAaDQaqcPwCExe/xEcHMxxNETkM1QqFUJCQqQOg6hdWOFMRL6Era7/YvL6Dz8/PxaGROQzIiMjoVAopA6DqF04cRMR+Qo/Pz+EhoZKHYbHYPJ6kqioKD7MEZHsKZVKVtaRV+PDHBH5Ck7U5IyfxEn8/f3ZLE9EshcREcGCkLxeZGSk1CEQEbkdcxNnfHo5BVtfiUjOFAoFH/pJFtRqNZfNISJZCw4O5kRNp2DyeoqAgAB2pyMi2QoPD4e/v7/UYRC5RHR0tNQhEBG5De9xjTF5bQJbX4lIrtjqSnLC1lcikiudTsdlwZrA5LUJKpWKhSERyU5ISAjUarXUYRC5FFsmiEiOeG9rGpPXZvALQ0RyExUVJXUIRC7H1lcikhutVgutVit1GB6JyWsz2PpKRHISFBTE7kckW6xwJiI54T2teUxeT4NfHCKSC7a6kpyx9ZWI5CIoKAg6nU7qMDwWk9fTUKvVXASdiLxeYGAggoODpQ6DyK1Y4UxEchAbGyt1CB6NyWsLWBgSkbeLi4vjDOoke2x9JSJvp9PpONa1BUxeW6DRaNhiQUReKzg4mAUh+QxWOBORN2Ora8uYvLZCTEyM1CEQEbULC0LyJWx9JSJvFRISgsDAQKnD8HhMXlshMDCQhSEReZ3w8HBoNBqpwyDqUGx9JSJvxMrm1mHy2kqxsbHw8+PHRUTewc/Pj71GyCep1WpERERIHQYRUauFhYVBrVZLHYZXYDbWSgEBAazNJSKvERkZiYCAAKnDIJJEbGws/P39pQ6DiKhFfn5+iIuLkzoMr8HktQ0iIyOhUqmkDoOI6LRY2Ua+TqlU8mGQiLwCK9vahslrG7BmhIi8QVxcHIc5kM8LCwvjTNtE5NECAwM5zKGN+HTTRiEhISwMichjabVahIaGSh0GkUdISEjgGsdE5LF4j2o7Jq/twC8aEXmq+Ph4qUMg8hhqtRqRkZFSh0F0WjabDStWrMCYMWMwYMAAXHbZZXjttdcghHA6LjMzE/feey+GDBmCQYMG4YYbbkBhYWGz5924cSPOOussp5/+/fs7HZORkYFhw4Zh2LBhWLt2rdO+P//8E9dddx2sVqvr3iw5REZGcmmcdmAH63ZQq9WIiopCaWmp1KEQETlERERwaRyiU8TExECv18NisUgdClGTVq9ejQ8//BBPP/000tPTsW/fPjz++OMIDg7GpEmTAAB5eXmYPHkyrr76atx1113Q6XQ4evRoi3Ox6HQ6fP75503uO3ToEF5++WWsXLkSQgjcc889GDJkCLp16war1Yonn3wS8+fP53hMN/D39+eKAO3Eb2M7RUdHQ6/Xw2w2Sx0K+TibzYZXXnkFX375JcrKyhAdHY1x48Zh5syZjh4CRqMRS5cuxffffw+9Xo/ExERMmjQJ1113XbPn3bhxIx5//HGnbSqVCrt373b8npGRgTVr1gAAbr31VkyZMsWx788//8RTTz2F9957jwVfB1AqlVwjjqgJfn5+iI+PR25urtShEDXpjz/+wMUXX4yLLroIAJCYmIivv/4af/31l+OY5cuX48ILL8QDDzzg2JacnNziuRUKBaKioprcl5WVhW7dumHw4MEAgG7dujm2ZWRkoH///ujTp8+ZvDVqRnx8PJRKpdRheCU+UbZTQ2GYk5MjdSjk41pTY/vcc8/h119/xbPPPouEhAT8+OOPePrppxEdHY2LL7642XOzxtZ7sCAkal5ISAiCg4NRXV0tdShEjfTr1w8ff/wxsrOzkZqaikOHDuF///sfHnroIQCA3W7Hjh07MG3aNMycORMHDx5EYmIipk+fjhEjRpz23EajEZdeeinsdjt69uyJ++67D126dAFQn6xmZ2ejsLAQQghkZ2eja9euyMvLw8aNG/HBBx+4/b37ouDgYM5NcQb4VHkGGr58er1e6lDIh7Wmxnbv3r0YO3YsBg4cCACYOHEiPvroI/z111+nTV5ZY+sdQkJCEBYWJnUYRB4tPj4eNTU1sNvtUodC5GT69OkwGAwYO3YslEolbDYbZs2ahSuvvBIAUFFRAaPRiNWrV+Oee+7B7NmzsXPnTsyePRtvvfWWo2w/VWpqKhYtWoRu3bqhuroaa9euxS233IINGzYgLi4OaWlpuO+++3D77bcDAO6//36kpaVhxowZmD17Nnbt2oVXX30V/v7+ePjhhzFgwIAO+0zkSqFQcG6KM8Tk9QzFxcWhurqahSFJpqUaWwDo27cvtm3bhgkTJiAmJga//fYbcnJyMHfu3NOemzW2ns/f3x8JCQlSh0Hk8VQqFaKjo1FcXCx1KEROvvnmG3z55ZdYsmQJ0tPTcejQISxZssQxDKjhGXP48OGYPHkyAKBHjx7Yu3cvPvroo2aT1379+qFfv35Ov48bNw4fffQR7r33XgDAdddd5zSE6NNPP4VWq0Xfvn0xduxYvP/++yguLsbcuXOxadOmFsfY0unFxMTwMzxDTF7PUEBAAOLi4nD8+HGpQyEf1VKNLQDMmzcPCxcuxMiRI+Hv7w+FQoEFCxacthaVNbbeITExkV2ziVopKioKlZWVMJlMUodC5PDCCy9g+vTpuOyyywDUVw4fP34cb775JsaNG4fw8HD4+/sjPT3d6XWdO3fGnj17Wn2dgIAA9OjRA3l5eU3uP3HiBF599VVkZGTgr7/+QkpKiuPHarUiOzsb3bp1a/8b9XENE77SmeETjwtERESgurqaY2lIEi3V2ALAe++9hz///BMrVqxAfHw8du/e7RjzOmTIkCbPyxpbzxceHo7g4GCpwyDyGgqFAgkJCcjKypI6FCKHuro6+Pk5r16pVCodS+UEBASgd+/eyM7OdjomJyenTV1QbTYbjhw5ggsvvLDJ/c899xxuueUWxMXFYd++fU5L5FitVvYyPENcatM1mLy6SGJiIo4ePcq1sKjDtVRjW1dXh5deegkvvfSSY1xs9+7dcejQIaxdu7bZ5PVUrLH1LA29PoiobbRaLaKiolBWViZ1KEQAgGHDhmHVqlWIj49Heno6Dh48iHXr1mH8+PGOY6ZNm4YHH3wQ/fv3x6BBg7Bz505s374dq1evdhwzb948xMTE4P777wcAvPrqq+jbty+Sk5NRXV2NjIwMFBYW4pprrmkUw48//oicnBw8/fTTAIDevXsjKysLP/zwA4qKiqBUKpGamurOj0HWIiIioNVqpQ5DFpi8uoi/vz+SkpIa1YoRuVtLNbZWqxVWq7VRbZ+fn1+balFZY+tZkpKSOLswUTvFxMTAYDCgrq5O6lCIMG/ePKxcuRJPPfUUKioqEB0djWuvvRZ33nmn45gRI0bgiSeewJtvvolnn30WqampePHFF3Huuec6jiksLHQq66uqqrBgwQKUlZUhJCQEvXr1wttvv92o+3FdXR0WL16M559/3vE8ERcXh0cffRSPP/44VCoVnn76aa4j3k4ajYaVzS6kEA1PuOQSRUVFrM2lDvXYY4/h559/xvz58x01tgsXLsT48eMd68FNmzYNlZWVmDdvHuLj4/H777/jqaeewkMPPYTrr78eQOtqbL///nt88MEHjQq+H3/8EStXrsQ777wDPz8/FBUV4corr8TSpUtRVFSE5cuXY/PmzSz4XCQqKooFIdEZMplMOHr0KPgYRETu4ufnh/T0dKjVaqlDkQ0mry4mhEBmZiZqa2ulDoV8RE1NDVauXInvvvvOUWN72WWX4c4770RAQAAAoKysDMuWLcNPP/0EvV6P+Ph4XHvttZg8ebKjlnbatGlISEhwdBlasmQJvvvuO6ca23vvvRc9e/Z0un5dXR0mTpyI559/Hj169HBsX79+PVasWAGVSoX/+7//c3RZpjOjVquRnp7eqLWdiNquoqKCEy4SkdskJSVxKTsXY/LqBmazGUePHmU3SSJyKYVCgbS0NAQGBkodCpFs5OTkcMJFInK5sLAwJCUlSR2G7LDq3g1UKhXXXSQil4uJiWHiSuRiXG6KiFxNrVYzF3ATJq9uEhYWxm4CROQyQUFBXB+OyA38/f2RnJwsdRhEJBMKhQLJyckc3uMm/FTdKD4+nutaEtEZUyqVSEpK4vpwRG6i1WoRGxsrdRhEJAPx8fGcoNKNmLy6kVKpRHJyMh84ieiMJCcnsyKMyM2ioqIQHBwsdRhE5MVCQ0MREREhdRiyxuTVzQIDA1mbS0TtFh8fD51OJ3UYRLKnUCiQmJjomKWdiKgtOOdNx2Dy2gEiIyP58ElEbRYeHo7IyEipwyDyGQ3jX9ljiojaomGcq1KplDoU2WPy2gEavtBcoJiIWisoKIg1uEQSCAoKQlxcnNRhEJEXiYuL42oAHYTJawdRKpVISUnhdPxE1KKAgAB06tSJrT9EEomMjGSvByJqlbCwMN4vOhCT1w6kUqmQkpLCqbOJqFl+fn6s6CLyAHFxcQgJCZE6DCLyYDqdDomJiVKH4VOYRXWwwMBAridHRM1KSkriFPtEHkChUCApKYldAYmoSRqNhmPkJcDkVQLBwcGIj4+XOgwi8jCxsbFs6SHyIA09IbhUFRGdLCAgACkpKZygSQJMXiXC8TREdLLQ0FBER0dLHQYRncLf358PqUTkoFQqkZqaymW1JMLkVUIcT0NEQP1wAo6ZIfJcarUaKSkp7B5I5OMUCgU6derEFUQkxORVQhxPQ0T+/v7o1KkTJ3Ij8nBBQUGcs4LIxyUlJUGr1Uodhk/j05LEGsbTsOsBke9h1yMi7xISEsI5K4h8VFxcHEJDQ6UOw+cxefUA/v7+SE1N5XgaIh+iVCrRuXNnzixM5GU4ZwWR74mMjERUVJTUYRCYvHoMtVqNTp06cTwNkQ9oaHFl4krknThnBZHvCAkJQVxcnNRh0D+YvHoQrVbLBJZI5vz8/JCamsqx7kRerGHOCo59I5K3oKAgJCUl8dncgzB59TDBwcGc0ZBIppi4EslHw5wVOp1O6lCIyA0CAwORkpLCCRU9jEIIIaQOghqrqalBTk4O7Ha71KEQkQs0JK5BQUFSh0JELmS325GXl4fq6mqpQyEiFwkKCuL6zh6KyasHMxqNyM7OZgJL5OUaWmjYxZBInoQQyMvLQ1VVldShENEZYuLq2Zi8erja2lpkZ2fDZrNJHQoRtYNCoUBqaioTVyKZE0KgoKAAlZWVUodCRO2k1WrZVdjD8S/j4QIDA7mMDpGXUigUbHEl8hEKhQKJiYkIDw+XOhQiagcmrt6BLa9eoq6uDtnZ2bBarVKHQkStoFAo0KlTJwQHB0sdChF1sMLCQpSXl0sdBhG1UnBwMJKTk5m4egEmr17EZDIhKyuLCSyRh2PiSkRFRUUoKyuTOgwiakFoaCiXw/EiTF69jNlsRlZWFiwWi9ShEFETlEolUlJSOKswEaGkpAQlJSVSh0FEzYiIiEB8fDwTVy/C5NULmc1mZGdnw2w2Sx0KEZ1EpVIhJSUFarVa6lCIyEOUlpaiuLhY6jCI6BTR0dGIjY2VOgxqIyavXspisSAnJwd1dXVSh0JE+Hcxc39/f6lDISIPU15ejsLCQqnDIKJ/xMfHIzIyUuowqB2YvHoxm82G/Px8LoxOJDFO9EBELamurkZeXh7XbieSkJ+fHxITExEaGip1KNROTF69nBACxcXFnBSCSCKRkZGIi4vjeBkiapHJZEJubi5MJpPUoRD5nICAAKSkpECj0UgdCp0BJq8yceLECRw/fhz8cxJ1nISEBEREREgdBhF5EfaaIup4Wq0WycnJHNojA0xeZaSmpga5ubmw2WxSh0Ika0qlEsnJydDpdFKHQkReSAiBkpISlJaWSh0Kkeyxh5S8MHmVGbPZjNzcXE7kROQmarUanTp14ozCRHTG9Ho9CgoKOA6WyA0UCgUSExMRFhYmdSjkQkxeZchut6OgoAB6vV7qUIhkRafTITk5GUqlUupQiEgmamtrkZuby/XbiVwoICAAnTp1QmBgoNShkIsxeZUxTs1P5DrR0dGIiYlhtyMicjmr1Yq8vDzU1NRIHQqR1+P4Vnlj8ipzNTU1yMvLg9VqlToUIq8UEBCApKQkaLVaqUMhIhkTQqCwsBAVFRVSh0LktSIiIhAfH8+KZhlj8uoDLBYLcnNzUVtbK3UoRF4lJCQEiYmJ7CZMRB2moqIChYWFXD2AqA0UCgUSEhIQHh4udSjkZkxefYQQAqWlpSgtLWWBSNQCPz8/xMfHsxAkIknU1tYiPz+f68EStYJarUZSUhLHt/oIJq8+hgUi0ekFBgYiKSmJswkTkaTsdjuKi4tRXl4udShEHisyMhKxsbHw8/OTOhTqIExefZDdbkdJSQnKysqkDoXIo3BSJiLyNAaDAfn5+Zy7gugkKpUKiYmJnI/CBzF59WFGoxH5+fkwm81Sh0IkKU7KRESezGaz4fjx41wCjwhsbfV1TF59HLslka/jpExE5C30ej2OHz8Om80mdShEHY4VzQQweaV/1NTUID8/n4ukk8/gpExE5I2sViuOHz+OqqoqqUMh6jARERGIjY1lRTMxeaV/2Ww2FBUV4cSJE1KHQuRWISEhiIuLg0qlkjoUIqJ20ev1KCws5FhYkrWAgAAkJiZCp9NJHQp5CCav1Eh1dTUKCgpYIJLsqNVqxMfHsxAkIlmwWq0oKipCZWWl1KEQuVx4eDji4uLY2kpOmLxSk2w2G0pKSlBRUcF1Ycnr+fn5ISYmBpGRkZxJmIhkx2AwoLCwkMvgkSyoVCrEx8cjODhY6lDIAzF5pdMymUwoLi7m2BryWmFhYYiLi4O/v7/UoRARuY0QAidOnEBJSQl7TpFXUiqViI6OZkUznRaTV2qVmpoaFBUVoba2VupQiFpFo9EgISEBQUFBUodCRNRhbDYbysrKUFZWxp5T5BUUCgUiIiIQExPDLsLUIiav1GpCCOj1ehQXF3NWYvJYSqUSsbGxCA8PZ80tEfkss9mM4uJirg1LHi00NBSxsbGcQJFajckrtZndbkd5eTlKS0tht9ulDofIgVPpExE5MxqNKCoqgtFolDoUIoegoCDExcWxdxS1GZNXajer1eqY1IlISlqtFnFxcQgMDJQ6FCIij6TX61FUVMSeUyQplUqF2NhYhIaGSh0KeSkmr3TG6urqUFxcjOrqaqlDIR8THByM6Oho1twSEbWC3W5HRUUFSkpK2HOKOlTDZEwRERHw8/OTOhzyYkxeyWUMBgOKi4s5qRO5XWhoKKKjo6HRaKQOhYjI61itVpSXl6OiogI2m03qcEjG/Pz8EB4ezsmYyGWYvJLLGY1GlJWVcXkdcimFQuFIWtVqtdThEBF5PbvdjhMnTqCsrIzdicmllEolIiMjERERwaXqyKWYvJLbmM1mlJWVobKykt2TqN0UCgXCw8MRFRXF2QiJiNxACIGqqiqUlZWx9xSdkYCAAERFRSE8PJzdg8ktmLyS29lsNlRUVKC8vJwLp1Or+fn5ISIiAlFRUay1JSLqIAaDAeXl5ZzHgtpErVYjKioKYWFhXKaO3IrJK3UYu90OvV6P8vJy1NXVSR0OeaiGrkaRkZEcH0NEJJG6ujqUlZVBr9eDj4rUnODgYERGRkKn00kdCvkIJq8kCYPBgLKyMhgMBqlDIQ8RGBiI8PBwhIWFsasREZGHsFgsqKio4ORO5NAwCVNkZCSH81CHY/JKkmqo2a2qquK4WB+kVCoRFhaG8PBwzhxMROTBGiZ30uv1MBqNUodDEtBoNI5KZvaMIqkweSWPYLPZUFVVhcrKStTU1EgdDrmZVqtFeHg4QkJC2MpKRORlzGYzKisrodfrYTKZpA6H3CggIABhYWEIDQ1lJTN5BCav5HEsFgsqKytRWVnJQlFG1Gq1owBkNyMiInmora11JLKclFEe/P39ERISgrCwMAQFBUkdDpETJq/k0Wpra6HX66HX67kGnRfy9/dHaGgowsLCEBgYKHU4RETkJkII1NTUoLKykkOBvJCfnx9CQkIQGhoKnU7HGYPJYzF5Ja/RkMhWVVXBbDZLHQ41Q6VSQafTISQkBFqtlgUgEZGPsdvtqK6uRmVlJQwGA2cr9lAKhQLBwcEIDQ1FcHAwh/GQV2DySl6pIZE1GAxcdkdifn5+0Gq10Ol00Ol0UKvVUodEREQewmq1orq6GgaDAQaDgTMWS0ypVEKr1SI4OBghISGceIm8DpNX8npWqxVGoxEGgwE1NTUcJ9sBNBqNI1kNCgpibS0REbVICIHa2lpHIstZi92voYK5oZJZrVazR5QPW7BgATZu3Ig//vhD6lDajU+c5PUaJhZISEhA165d0aNHDyQnJyMiIoKtgC6iVCoRGhqKxMREdO/eHV26dEFcXBx0Oh0TVyIiahWFQoGgoCDExMQgLS0NPXv2RKdOnRAZGcmZbF1EoVBAq9UiNjbW8RmnpKQgKioKGo1G0sR16tSpUCgUePbZZ522b9y4sc1xpaamYtmyZa06ds+ePZg4cSJiY2Oh0WjQtWtX3HbbbTh8+HCbrimVBQsWoF+/flKH4TH8pQ6AyNUaJgkKDQ0FUD97cU1NjeOH42VbplKpoNFoEBgYCK1Wi8DAQNbUEhGRSymVSoSEhCAkJARA/bJ5DWW10WhEbW2txBF6PoVC4SirdTodAgMDPbpSWaPRYMmSJZg5cybCw8Pdfr0vvvgC11xzDUaPHo13330X6enpKCkpwUcffYTHH38cH3zwgdtjaC8hBLvZN8Fzv91ELtKwRlliYiK6deuG7t27IykpCdHR0QgJCfHp1tmGQi88PBzx8fGOWtpu3bqhU6dOiI6ORlBQEBNXIiJyu4ZkNj4+Hunp6ejVqxfS09ORmJiIyMhI6HQ6+Pv7brtLw3jViIgIJCQkoHPnzujZsyfS0tIQGxsLrVbr0YkrAIwcORJxcXFYvHjxaY9bv349evfuDbVajdTUVLzwwguOfcOHD0dOTg5mz54NhULR7DOK0WjEtGnTcPnll+Ozzz7DyJEj0blzZwwePBj/+c9/8PrrrzuO3b59OwYNGgS1Wo34+Hg88sgjTks/DR8+HLNmzcLcuXMRERGBuLg4LFiwwLH/pptuwvXXX+90fYvFgqioKKxbtw5A/URmixcvRufOnREYGIi+ffvi448/dhy/bds2KBQKfP311+jfvz/UajXeeecdLFy4EHv37nW814yMDABAZWUlZsyY4XieveSSS7B3716nGJ599lnExsYiODgY06dPl8U8Mb57ByCf1ZDMnkwIAZPJ5PRTV1cHs9ksm1kSlUolNBqNo0VVo9Fw7AsREXksPz8/BAYGNlpqzWq1Osrphv/W1dXJZnkepVIJtVrtKKcb/i2HxF2pVOKZZ57BTTfdhFmzZiEpKanRMbt378Z1112HBQsW4Prrr8ePP/6Iu+66C5GRkZg6dSo++eQT9O3bF7fffjtuu+22Zq/1zTffoKysDHPnzm1yf8OzYEFBAS6//HJMnToV69atw8GDB3HbbbdBo9E4Jahr167FAw88gF9++QU//fQTpk6diqFDh2LUqFGYNGkSJk6cCIPBAJ1O57i+0WjEhAkTAACLFy/GO++8g9deew1du3bFjh07cPPNNyM6OhrDhg1zXOeRRx7Bf/7zH6SlpUGj0WDOnDnYtGkTtmzZAgCOnoUTJ05EYGAgvv76a4SGhuL111/HiBEjcPjwYURERODDDz/EggUL8PLLL+OCCy7A22+/jeXLlyMtLa31fzAP5P3/FxC5gEKhcCR2JxNCwGw2OyW1ZrMZVqsVNpvNY7pz+Pn5wd/fHwEBAfD392/0b7VajYCAAKnDJC8hhwkdiEi+Gso2rVbrtN1isTgSWYvFApvNBqvV6vjxlDIbQJPldEOyKvfyesKECejXrx/mz5+Pt956q9H+F198ESNGjMDjjz8OAOjWrRv279+P559/HlOnTkVERASUSiWCg4MRFxfX7HWOHDkCAOjRo8dp43nllVeQnJyMlStXQqFQoEePHjh+/DgefvhhPPHEE47W7LPPPhvz588HAHTt2hUrV67Ed999h1GjRmH06NHQarXYsGEDbrnlFgDAe++9h7FjxyI4OBgmkwnPPPMMtmzZgiFDhgAA0tLSsHPnTrz++utOyeuiRYswatQox+8NPQ5Ofq87d+7Er7/+ipKSEkcPwv/85z/YuHEjPv74Y9x+++1YtmwZpk+fjunTpwMAnnrqKWzZssXrW1+ZvBKdhkKhcNR6NkUIAbvd7pTMnvzvpn5v6Xon//j5+Tn9u6nkNCAgwOO7CbXF1KlTsXbtWixevBiPPPKIY/vGjRsxYcKENrWEp6am4v7778f999/f4rF79uzBM888gx07dkCv1yM5ORnDhw/HQw89hG7durXnrXQoJpxE5OsCAgIQEBCA4ODgJvc3jCE8OaE9Nbm12WytKmeaOsbPzw9KpbLZn4YyW6lU+nyvpyVLluCSSy7Bgw8+2GjfgQMHMG7cOKdtQ4cOxbJly2Cz2Vq9vE9rnxcOHDiAIUOGOP1Nhg4dCoPBgPz8fHTq1AlAffJ6svj4eJSUlACor4y47rrr8O677+KWW25BTU0NPv30U/z3v/8FABw9ehRGo9EpKQUAs9mMc845x2nbgAEDWox57969MBgMiIyMdNpeW1uLY8eOOd7XHXfc4bR/yJAh2Lp1a4vn92RMXonOgEKhcBRK5Dqc0KH1OKEDEVHrKBQKRwUwSeuiiy7C6NGj8eijj2Lq1KluuUZDxfPBgwcdrZ1n4tQWcYVC4dRVfdKkSRg2bBhKSkqwefNmBAYGYsyYMQAAg8EAAPjyyy+RmJjodJ5TG0hO7VHQFIPBgPj4eGzbtq3RvlOHxsmNfJpriEg2OKEDJ3QgIiJ5e/bZZ/H555/jp59+ctres2dP7Nq1y2nbrl270K1bN0djgUqlarHi9tJLL0VUVBSee+65JvdXVlY6rvfTTz85tdTu2rULwcHBTY7Jbc7555+P5ORkfPDBB3j33XcxceJER8Lbq1cvqNVq5ObmokuXLk4/ycnJpz1vU+/13HPPRVFREfz9/RudLyoqyvG+fvnlF6fX/fzzz61+Px5LEBF5kClTpohx48aJTz75RGg0GpGXlyeEEGLDhg3i5FvW77//Lvz8/MSiRYvEoUOHxJo1a0RgYKBYs2aNEEKI8vJykZSUJBYtWiQKCwtFYWFhk9f75JNPBADx448/njau/Px8ERQUJO666y5x4MABsWHDBhEVFSXmz5/vOGbYsGEiJCRELFiwQBw+fFisXbtWKBQK8e233wohhPjiiy9EYGCgqK6udrzm888/F4GBgaKqqkoIIcRTTz0levToITZt2iSOHTsm1qxZI9Rqtdi2bZsQQoitW7cKAOLss88W3377rTh69KjIz88Xc+bMEb1793a8V6PRKIQQYuTIkeKqq64Sv/32mzh8+LCYM2eOiIyMFOXl5UIIIT744AOhVqvFm2++KQ4ePCgee+wxERwcLPr27dvKvxgREVHLGsr3k91yyy1Co9E4le+7d+92Kt8zMjKcynchhBg1apQYO3asyM/PF6Wlpc1ec+PGjSIgIEBcddVVYvPmzSIrK0v89ttv4qGHHhLXX3+9EOLf8v3uu+8WBw4cEBs3bmyyfL/vvvuczj1u3DgxZcoUp22PPfaY6NWrl/D39xc//PBDo32RkZEiIyNDHD16VOzevVssX75cZGRkCCH+Ld9PnDjh9Lp3331XaLVasWfPHlFaWirq6uqE3W4XF1xwgejbt6/45ptvRFZWlti1a5eYN2+e+O2334QQQvz3v/8VGo1GrF69Whw6dEg88cQTsijfmbwSkUc5uXA777zzxK233iqEaJy83nTTTWLUqFFOr33ooYdEr169HL+npKSIpUuXnvZ6S5YsEQBERUXFaY+bN2+e6N69u7Db7Y5tL7/8stDpdMJmswkh6gu3Cy64wOl1AwcOFA8//LAQQgiLxSKioqLEunXrHPtvvPFGRwFaV1cngoKCGiXS06dPFzfeeKMQ4t/CbePGjU7HzJ8/v1GB9MMPP4iQkBBRV1fntD09PV28/vrrQgghhgwZIu666y6n/YMHD/b6wo2IiDxLU8lrVlaWUKlU4tT2tI8//lj06tVLBAQEiE6dOonnn3/eaf9PP/0kzj77bKFWqxu99lS//fabuPrqq0V0dLRQq9WiS5cu4vbbbxdHjhxxHLNt2zYxcOBAoVKpRFxcnHj44YeFxWJx7G9t8rp//34BQKSkpDg9LwghhN1uF8uWLRPdu3cXAQEBIjo6WowePVps375dCNF88lpXVyeuueYaERYWJgA4kviqqipx7733ioSEBBEQECCSk5PFpEmTRG5uruO1Tz/9tIiKihI6nU5MmTJFzJ071+vLd3b6JyKPxQkd6nFCByIi8nYNw1lOlpqaCpPJ1Gj7Nddcg2uuuabZc5133nmNhsA0Z8CAAVi/fv1pjxk2bBh+/fXXZvc3NbZ048aNjbb17Nmz2ecKhUKB++67D/fdd1+T+4cPH97ka9VqtdPwoQbBwcFYvnw5li9f3mzc8+bNw7x585y2LVmypNnjvQGTVyLyWJzQ4V+c0IGIiIh8HZNXIvJozz77LPr164fu3bs7bXfHhA4bNmxotL+yshJhYWHo2bMn1q9fDyGEo/X1TCd0+Prrr5ud0OHkNd9ao6UJHVJTU5t8XcOEDpMnT3Zsk8WEDkRERCQ7nG2YiDzaWWedhUmTJjXqFjNnzhx89913ePLJJ3H48GGsXbsWK1eudOpinJqaih07dqCgoABlZWVNnl+r1eLNN9/El19+ibFjx2LLli3Izs7G77//jrlz5zq61N51113Iy8vDvffei4MHD+LTTz/F/Pnz8cADD7R5nd2bbroJr732GjZv3oxJkyY5tgcHB+PBBx/E7NmzsXbtWhw7dgz/+9//sGLFCqxdu/a050xNTUVWVhb++OMPlJWVwWQyYeTIkRgyZAjGjx+Pb7/9FtnZ2fjxxx/x2GOP4ffffwcA3HfffVi9ejXWrFmDw4cPY/78+di3b1+b3g8RERFRR2DySkQeb9GiRU5db4H6VsUPP/wQ//3vf9GnTx888cQTWLRokVP34kWLFiE7Oxvp6emIjo5u9vzjxo3Djz/+iICAANx0003o0aMHbrzxRuj1ejz11FMAgMTERHz11Vf49ddf0bdvX9xxxx2YPn06/u///q/N72fSpEnYv38/EhMTMXToUKd9Tz75JB5//HEsXrwYPXv2xJgxY/Dll1+ic+fOpz3nNddcgzFjxuDiiy9GdHQ03n//fSgUCnz11Ve46KKLMG3aNHTr1g033HADcnJyEBsbCwC4/vrr8fjjj2Pu3Lno378/cnJycOedd7b5PRERERG5m0K0drYSIiIiIiIiIomw5ZWIiIiIiIg8HpNXIiIiIiIi8nhMXun/269jAQAAAIBB/tbT2FEWAQAA7MkrAAAAe/IKAADAnrwCAACwJ68AAADsySsAAAB78goAAMCevAIAALAnrwAAAOzJKwAAAHvyCgAAwJ68AgAAsCevAAAA7MkrAAAAe/IKAADAnrwCAACwJ68AAADsySsAAAB78goAAMCevAIAALAnrwAAAOzJKwAAAHvyCgAAwJ68AgAAsCevAAAA7MkrAAAAe/IKAADAnrwCAACwJ68AAADsySsAAAB78goAAMCevAIAALAnrwAAAOzJKwAAAHvyCgAAwJ68AgAAsCevAAAA7MkrAAAAe/IKAADAnrwCAACwJ68AAADsBVGR8RkUGFDLAAAAAElFTkSuQmCC\n"
          },
          "metadata": {}
        }
      ],
      "source": [
        "# plot 4 - pie chart for converted vs not converted in each group\n",
        "# i know pie charts are not always the best but i like them lol\n",
        "\n",
        "fig, axes = plt.subplots(1, 2, figsize=(10, 5))\n",
        "\n",
        "ctrl_vals = [control_group['conversion'].sum(),\n",
        "             len(control_group) - control_group['conversion'].sum()]\n",
        "trt_vals  = [treatment_group['conversion'].sum(),\n",
        "             len(treatment_group) - treatment_group['conversion'].sum()]\n",
        "\n",
        "axes[0].pie(ctrl_vals, labels=['Converted', 'Not Converted'],\n",
        "            colors=['steelblue', 'lightgray'], autopct='%1.1f%%', startangle=90)\n",
        "axes[0].set_title('Control Group')\n",
        "\n",
        "axes[1].pie(trt_vals, labels=['Converted', 'Not Converted'],\n",
        "            colors=['darkorange', 'lightgray'], autopct='%1.1f%%', startangle=90)\n",
        "axes[1].set_title('Treatment Group')\n",
        "\n",
        "plt.suptitle('Conversion Split by Group', fontsize=13)\n",
        "plt.tight_layout()\n",
        "plt.show()"
      ],
      "id": "hnhQRuUSDJGg"
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "id": "I06HJPu3DJGi",
        "outputId": "a3612045-0559-4903-d8f6-ed971f654f46"
      },
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "t-statistic : -4.2146\n",
            "p-value     : 0.0\n",
            "\n",
            "p-value is less than 0.05 so the difference is significant\n"
          ]
        }
      ],
      "source": [
        "# separating revenue for each group\n",
        "ctrl_revenue = df[df['variant'] == 'Control']['revenue']\n",
        "trt_revenue  = df[df['variant'] == 'Treatment']['revenue']\n",
        "\n",
        "# running the t-test\n",
        "t_stat, p_value = stats.ttest_ind(ctrl_revenue, trt_revenue)\n",
        "\n",
        "print('t-statistic :', round(t_stat, 4))\n",
        "print('p-value     :', round(p_value, 4))\n",
        "print()\n",
        "\n",
        "if p_value < 0.05:\n",
        "    print('p-value is less than 0.05 so the difference is significant')\n",
        "else:\n",
        "    print('p-value is greater than 0.05 so no significant difference')"
      ],
      "id": "I06HJPu3DJGi"
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "id": "YLdrPW6PDJGj",
        "outputId": "72fa3bc8-7dbb-4e15-db53-ebeaefda1daa"
      },
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "Control group:\n",
            "  mean : 4.0808\n",
            "  95% CI : [ 3.7364 , 4.4252 ]\n",
            "\n",
            "Treatment group:\n",
            "  mean : 5.219\n",
            "  95% CI : [ 4.8171 , 5.6208 ]\n"
          ]
        }
      ],
      "source": [
        "# confidence interval for control\n",
        "n_ctrl     = len(ctrl_revenue)\n",
        "mean_ctrl  = ctrl_revenue.mean()\n",
        "std_ctrl   = ctrl_revenue.std()\n",
        "se_ctrl    = std_ctrl / np.sqrt(n_ctrl)\n",
        "ci_ctrl    = t_dist.interval(0.95, n_ctrl - 1, loc=mean_ctrl, scale=se_ctrl)\n",
        "\n",
        "print('Control group:')\n",
        "print('  mean :', round(mean_ctrl, 4))\n",
        "print('  95% CI : [', round(ci_ctrl[0], 4), ',', round(ci_ctrl[1], 4), ']')\n",
        "\n",
        "# confidence interval for treatment\n",
        "n_trt      = len(trt_revenue)\n",
        "mean_trt   = trt_revenue.mean()\n",
        "std_trt    = trt_revenue.std()\n",
        "se_trt     = std_trt / np.sqrt(n_trt)\n",
        "ci_trt     = t_dist.interval(0.95, n_trt - 1, loc=mean_trt, scale=se_trt)\n",
        "\n",
        "print()\n",
        "print('Treatment group:')\n",
        "print('  mean :', round(mean_trt, 4))\n",
        "print('  95% CI : [', round(ci_trt[0], 4), ',', round(ci_trt[1], 4), ']')"
      ],
      "id": "YLdrPW6PDJGj"
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "id": "31SvfyIjDJGl",
        "outputId": "6e5140f7-dfdc-4493-d546-78ff6b99f130"
      },
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "contingency table:\n",
            "conversion     0    1\n",
            "variant              \n",
            "Control     4179  541\n",
            "Treatment   4102  638\n"
          ]
        }
      ],
      "source": [
        "# making a contingency table first\n",
        "contingency_table = pd.crosstab(df['variant'], df['conversion'])\n",
        "print('contingency table:')\n",
        "print(contingency_table)"
      ],
      "id": "31SvfyIjDJGl"
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "id": "ZYHrqOUEDJGm",
        "outputId": "08633f76-e90d-4535-e312-d2b42bd7aa91"
      },
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "chi2 statistic : 8.472\n",
            "p-value        : 0.0036\n",
            "degrees of freedom : 1\n",
            "\n",
            "conversion rates are significantly different between groups\n"
          ]
        }
      ],
      "source": [
        "# running chi square test\n",
        "chi2_stat, p_chi2, dof, expected = stats.chi2_contingency(contingency_table)\n",
        "\n",
        "print('chi2 statistic :', round(chi2_stat, 4))\n",
        "print('p-value        :', round(p_chi2, 4))\n",
        "print('degrees of freedom :', dof)\n",
        "print()\n",
        "\n",
        "if p_chi2 < 0.05:\n",
        "    print('conversion rates are significantly different between groups')\n",
        "else:\n",
        "    print('no significant difference in conversion rates')"
      ],
      "id": "ZYHrqOUEDJGm"
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "id": "31L-IrZhDJGm",
        "outputId": "bc3a87b5-85e9-4f03-d7b8-fe4d3da191ec"
      },
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "Control CR   : 11.46%\n",
            "Treatment CR : 13.46%\n"
          ]
        }
      ],
      "source": [
        "# also printing the control and treatment conversion rates again for reference\n",
        "print('Control CR   :', f'{control_cr:.2%}')\n",
        "print('Treatment CR :', f'{treatment_cr:.2%}')"
      ],
      "id": "31L-IrZhDJGm"
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "id": "ePFVpne0DJGp",
        "outputId": "c1eaaf16-1cff-4bd0-e4b1-4cfe0df464b4"
      },
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "cohens d : 0.0867\n",
            "effect size is small\n"
          ]
        }
      ],
      "source": [
        "pooled_std = np.sqrt((std_ctrl**2 + std_trt**2) / 2)\n",
        "cohens_d   = (mean_trt - mean_ctrl) / pooled_std\n",
        "\n",
        "print('cohens d :', round(cohens_d, 4))\n",
        "\n",
        "if abs(cohens_d) < 0.2:\n",
        "    print('effect size is small')\n",
        "elif abs(cohens_d) < 0.5:\n",
        "    print('effect size is medium')\n",
        "else:\n",
        "    print('effect size is large')"
      ],
      "id": "ePFVpne0DJGp"
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "id": "RVN-pDodDJGs",
        "outputId": "6c531185-ce4c-4f5a-e0c6-96aefba22977"
      },
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "*********************************************\n",
            "           FINAL RESULTS SUMMARY\n",
            "*********************************************\n",
            "\n",
            "Group Sizes:\n",
            "  Control   : 4720\n",
            "  Treatment : 4740\n",
            "\n",
            "Conversion Rates:\n",
            "  Control   : 11.4619%\n",
            "  Treatment : 13.4599%\n",
            "\n",
            "T-Test (Revenue):\n",
            "  t-statistic : -4.2146\n",
            "  p-value     : 0.0\n",
            "  significant : Yes\n",
            "\n",
            "Confidence Intervals (95%):\n",
            "  Control   : [np.float64(3.7364), np.float64(4.4252)]\n",
            "  Treatment : [np.float64(4.8171), np.float64(5.6208)]\n",
            "\n",
            "Chi-Square Test (Conversion):\n",
            "  chi2    : 8.472\n",
            "  p-value : 0.0036\n",
            "  significant : Yes\n",
            "\n",
            "Effect Size:\n",
            "  Cohen's d : 0.0867\n",
            "***************************************************\n"
          ]
        }
      ],
      "source": [
        "print('*********************************************')\n",
        "print('           FINAL RESULTS SUMMARY')\n",
        "print('*********************************************')\n",
        "print()\n",
        "print('Group Sizes:')\n",
        "print('  Control   :', n_ctrl)\n",
        "print('  Treatment :', n_trt)\n",
        "print()\n",
        "print('Conversion Rates:')\n",
        "print('  Control   :', f'{control_cr:.4%}')\n",
        "print('  Treatment :', f'{treatment_cr:.4%}')\n",
        "print()\n",
        "print('T-Test (Revenue):')\n",
        "print('  t-statistic :', round(t_stat, 4))\n",
        "print('  p-value     :', round(p_value, 4))\n",
        "print('  significant :', 'Yes' if p_value < 0.05 else 'No')\n",
        "print()\n",
        "print('Confidence Intervals (95%):')\n",
        "print('  Control   :', [round(ci_ctrl[0],4), round(ci_ctrl[1],4)])\n",
        "print('  Treatment :', [round(ci_trt[0],4),  round(ci_trt[1],4)])\n",
        "print()\n",
        "print('Chi-Square Test (Conversion):')\n",
        "print('  chi2    :', round(chi2_stat, 4))\n",
        "print('  p-value :', round(p_chi2, 4))\n",
        "print('  significant :', 'Yes' if p_chi2 < 0.05 else 'No')\n",
        "print()\n",
        "print('Effect Size:')\n",
        "print(\"  Cohen's d :\", round(cohens_d, 4))\n",
        "print('***************************************************')"
      ],
      "id": "RVN-pDodDJGs"
    },
    {
      "cell_type": "markdown",
      "metadata": {
        "id": "_flaF6Y0DJGt"
      },
      "source": [
        "## conclusions\n",
        "\n",
        "so from what i can see the treatment group has a higher conversion rate than the control group. both the t-test and chi-square test show p-value less than 0.05 which means the difference is not just by chance\n",
        "\n",
        "but the cohens d is quite small which means even though the result is statistically significant the actual difference is not that big\n",
        "\n",
        "i think the company should still go with the treatment version because even a small improvement in conversion rate can add up to a lot over millions of users\n",
        "\n",
        "**things i found difficult:**\n",
        "- understanding what p-value actually means took me a while\n",
        "- the confidence interval formula was confusing at first\n",
        "- i still dont fully get cohens d but i know how to interpret the number\n",
        "\n",
        "overall i think the new version (treatment) is better and should be launched"
      ],
      "id": "_flaF6Y0DJGt"
    }
  ]
}
