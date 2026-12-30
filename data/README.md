# Data

The chatbot's knowledge base was built from documents supplied for the course or published by Fidelidade and by
Portuguese institutions. **They are not included in this repository**, because they belong to their owners and may
not be redistributed outside the academic scope.

| Source type | Used for |
|---|---|
| Fidelidade Savings product documents, general conditions and FAQs | Product answers |
| Fidelidade Academia FAQ | Financial literacy answers |
| Market overviews of savings products | Comparison with competitors |
| ASF, Banco de Portugal, CMVM and Todos Contam | Regulation and tax |

The notebook does not read these files. It calls an Azure OpenAI assistant by its ID, so running it needs
an Azure key and an assistant with its own document store.
