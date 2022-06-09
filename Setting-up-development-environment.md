This guide will show you how to set up UGuide on your local machine for development purposes.

# Initialize Backend Database, Create Admin User
You will need the initialize the backend database. This creates the Postgres tables and will add the default values such as activity types, permissions, roles, etc. which are defined in [learnlytics-backend/learnlytics/database/__init__.py](learnlytics-backend/learnlytics/database/__init__.py).
```
docker-compose exec backend ./create_metadb.py
```
Once running the `create_metadb.py` script you will be prompted to create an admin user.