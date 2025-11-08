

### Creditscore
- **Meaning**: A numerical value representing the customer’s creditworthiness (usually 300–850).

- **Missing values**:

    - Setting it to 0 is not a good idea, because 0 is an invalid credit score and will bias your model.
    - Better: fill with mean, median, or a placeholder like -1 if you want to mark missing data explicitly.


### Tenure

- Meaning: Number of years the customer has been with the bank.

- Missing values:

    - 0 can make sense if it means "new customer" or unknown tenure.
    - Otherwise, use median or mode to impute missing values.


### EstimatedSalary

- **Meaning**: The customer’s estimated annual salary.

- **Missing values**:

    - 0 is technically possible, but likely rare and can distort analysis.
    - Better: use median or mean.
    - Alternatively, leave missing and let model handle nulls.



### NumOfProducts

- Meaning: Number of products the customer holds (credit card, loan, savings, etc.)

- Missing values:

    - 0 can make sense if the customer has no products.
    - But confirm if 0 is realistic in your dataset.


### HasCrCard

- Meaning: Binary indicator (1 = has credit card, 0 = does not)

- Missing values:
    - Can safely set to 0, assuming missing = no credit card.



### IsActiveMember

- Meaning: Binary indicator if the customer is actively using the bank (1 = active, 0 = inactive)

- Missing values:
    - Can safely set to 0, assuming missing = inactive.


