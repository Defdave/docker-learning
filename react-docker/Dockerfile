# set the base image to create the image for react app
FROM node:20-alpine

# create a user with permissions to run the app
# -S flag creates a system user
# -G flag adds the user to the specified group
# This is done to avoid running the app as root user
# If the app is run as root, any security vulnerability in the app can be exploited to gain root access to the host machine
# It's a good practice to run applications as a non-root user
RUN addgroup app && adduser -S -G app app

# set the user to run the app
USER app

# set the working directory to /app
WORKDIR /app

# copy the package.json and package-lock.json files to the working directory
# This is done before copying the rest of the files to take advantage of Docker's caching mechanism
# If the package files haven't changed, Docker can use the cached layer for installing dependencies
COPY package*.json ./

# sometimes the ownership of the files in the working directory is changed to root
# and thus app can't access the files and throws an error -> permission denied
# to avoid this, we change the ownership of the files to the root user
USER root

# change the ownership of the /app directory to the app user
# chown -R <user>:<group> <directory>
# chown command changes the user and/or group ownership of a file or directory
RUN chown -R app:app .

# switch back to the app user
USER app

# install the dependencies
RUN npm install

# copy the rest of the files to the working directory
COPY . .

# expose port 5173 to tell Docker that the container listens on this port at runtime
EXPOSE 5173

# command to run the app
CMD npm run dev