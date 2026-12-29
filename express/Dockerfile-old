# use aan fficial image of Node.js runtime
FROM node:22-alpine

# set the eorking directory
WORKDIR /app

#copy all package.json files in the working directory
COPY package*.json ./

# install dependencies
RUN npm install

# copy all files in the current directory to the working directory
COPY . .

# expose the port on which the app will run
ENV PORT=3000

# run the app
CMD ["node", "index.js"]