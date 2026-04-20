# Salon Appointment Scheduler

A Bash and PostgreSQL project for managing salon services, customers, and appointments.

## Description

This project is part of the freeCodeCamp Relational Database curriculum.  
It lets a user:

- choose a salon service,
- enter a phone number,
- create a new customer if needed,
- book an appointment at a chosen time.

## Files

- `salon.sh` — main Bash script.
- `salon.sql` — database schema and seed data.

## Requirements

- Bash
- PostgreSQL

## How to run

1. Clone the repository.
2. Make sure PostgreSQL is installed and running.
3. Load the database schema and seed data.
4. Run the Bash script:

```bash
bash salon.sh
```

## Database setup

If needed, create and populate the database from the SQL file:

```bash
psql -U freecodecamp -d postgres -f salon.sql
```

If your environment already creates the database, connect to `salon` and run the schema file there instead.

## Project flow

- The script shows a numbered list of services.
- The user selects a service.
- The script asks for a phone number.
- If the customer is new, it asks for their name.
- The script asks for an appointment time.
- The appointment is saved in the database.

## Example

```text
~~~~~ MY SALON ~~~~~

Welcome to My Salon, how can I help you?

1) cut
2) color
3) perm
4) style
5) trim
```

## License

This project is part of freeCodeCamp educational work.

Signed by my GPG