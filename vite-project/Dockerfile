#set the base image to create the image for react app
FROM node:20-alpine

# create a user with permissions to run the app
# -S -> create a system user
# -G -> add the user to the group
# This is done to avoid running the app as root
# If the app is run as root, any vulnerabilities in the app can lead to a compromised system
# It's a good practice to run the app as a non-root user
RUN addgroup app && adduser -S -G app nodeapp

# set the working directory to /app
WORKDIR /app

USER root

# copy the package.json and package-lock.json files to the working directory
# This is done to install the dependencies before copying the rest of the files to take advantage of Docker's caching mechanism
#If the package.json files have not changed, Docker will use the cached layer and not reinstall the dependencies
COPY package*.json ./

RUN chown -R nodeapp:app /app

# set the user to run the app
USER nodeapp

RUN npm install

COPY . .

EXPOSE 5173

CMD [ "npm", "run", "dev" ]