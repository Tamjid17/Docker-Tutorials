#set the base image to create the image for react app
FROM node:20-alpine

# RUN addgroup app && adduser -S -G app nodeapp
# USER nodeapp

# set the working directory to /app
WORKDIR /app

# USER root

COPY package*.json ./

# RUN chown -R nodeapp:app /app

# USER nodeapp

RUN npm install

COPY . .

EXPOSE 5173

CMD [ "npm", "run", "dev" ]