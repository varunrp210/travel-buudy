# Multi-Device Setup Guide

This guide explains how to set up the Travel Buddy app so that all devices can see the same users and data.

## Problem

By default, each device runs its own local server and connects to its own local database. This means:
- Users registered on Device A are only visible on Device A
- Users registered on Device B are only visible on Device B
- Admin on Device A cannot see users registered on Device B

## Solution

You need to set up a **shared backend server** that all devices connect to. This server will use a **shared database** (either a shared local MongoDB or MongoDB Atlas).

## Setup Options

### Option 1: Shared Server on One Device (Recommended for Local Network)

This is the easiest setup for testing on a local network (e.g., all devices on the same WiFi).

#### Step 1: Choose One Device as the Server

Pick one device (Device A) to run the backend server. This device will:
- Run the backend server
- Host the shared MongoDB database (or connect to MongoDB Atlas)
- Be accessible from other devices on the network

#### Step 2: Configure the Server Device (Device A)

1. **Find the Server Device's IP Address**

   - **Windows**: Open Command Prompt and run `ipconfig`. Look for "IPv4 Address" (e.g., `192.168.1.100`)
   - **Mac/Linux**: Open Terminal and run `ifconfig` or `ip addr`. Look for your network interface IP (e.g., `192.168.1.100`)

2. **Configure Server Environment**

   Create or update `server/.env`:
   ```env
   MONGODB_URI=mongodb://localhost:27017/travelbuddy
   JWT_SECRET=your_jwt_secret_key_here
   PORT=5000
   CLIENT_ORIGIN=*
   ```

   **Important**: The server will now listen on `0.0.0.0`, making it accessible from other devices on your network.

3. **Start the Server**

   ```bash
   cd server
   npm start
   ```

   You should see output like:
   ```
   Server running on port 5000
   Server accessible at:
     - http://localhost:5000
     - http://127.0.0.1:5000
     - http://192.168.1.100:5000
   ```

   Note the IP address (e.g., `192.168.1.100`) - you'll need this for other devices.

#### Step 3: Configure Client Devices (Device B, C, etc.)

On each client device:

1. **Create `client/.env` file**:
   ```env
   REACT_APP_API_URL=http://192.168.1.100:5000
   ```
   
   **Replace `192.168.1.100` with the IP address of Device A (the server device).**

2. **Start the Client**

   ```bash
   cd client
   npm start
   ```

3. **Verify Connection**

   - Open the app in your browser
   - Open Developer Tools (F12) → Network tab
   - Try to register a new user or login
   - Check that API calls are going to `http://192.168.1.100:5000` (not localhost)

#### Step 4: Test Multi-Device Access

1. Register a user on Device B
2. Open the app on Device A (or Device C)
3. The new user should be visible in:
   - User search
   - Admin dashboard (if you're logged in as admin)
   - All other features

### Option 2: MongoDB Atlas (Cloud Database)

This option uses MongoDB Atlas (cloud database) so you can access the same data from anywhere, even if devices are on different networks.

#### Step 1: Set Up MongoDB Atlas

1. Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Create a free account
3. Create a new cluster (free tier is fine)
4. Create a database user
5. Whitelist IP addresses (use `0.0.0.0/0` to allow from anywhere, or specific IPs)
6. Get your connection string (looks like: `mongodb+srv://username:password@cluster.mongodb.net/travelbuddy`)

#### Step 2: Configure Each Device

On **each device** (including the server):

1. **Server `.env`** (`server/.env`):
   ```env
   MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/travelbuddy
   JWT_SECRET=your_jwt_secret_key_here
   PORT=5000
   CLIENT_ORIGIN=*
   ```

2. **Client `.env`** (`client/.env`):
   ```env
   REACT_APP_API_URL=http://YOUR_SERVER_IP:5000
   ```
   
   Or if you have a domain:
   ```env
   REACT_APP_API_URL=https://your-domain.com
   ```

#### Step 3: Run the Application

- **On the server device**: Run `npm run server` (or `npm start` in server directory)
- **On client devices**: Run `npm run client` (or `npm start` in client directory)

### Option 3: Shared Local MongoDB on Network

If you have MongoDB running on a dedicated machine on your network:

1. **On the MongoDB server**: Ensure MongoDB is configured to accept connections from other devices
   - Edit `mongod.conf` or start MongoDB with `--bind_ip 0.0.0.0`

2. **On each device**: Update `server/.env`:
   ```env
   MONGODB_URI=mongodb://MONGODB_SERVER_IP:27017/travelbuddy
   ```

3. **Configure clients** as in Option 1, Step 3

## Troubleshooting

### Issue: "Cannot connect to server" from other devices

**Solutions:**
1. **Check Firewall**: Ensure port 5000 is open on the server device
   - Windows: Allow port 5000 in Windows Firewall
   - Mac/Linux: Check firewall rules (`sudo ufw allow 5000`)

2. **Check IP Address**: Verify you're using the correct IP address
   - Make sure all devices are on the same network
   - Try pinging the server IP from client devices

3. **Check Server Status**: Ensure the server is running and listening on `0.0.0.0`

### Issue: "CORS error" in browser console

**Solution:**
Update `server/.env`:
```env
CLIENT_ORIGIN=http://localhost:3000,http://192.168.1.101:3000,http://192.168.1.102:3000
```
Replace with actual client IPs, or use `*` for development (less secure).

### Issue: Users still not visible across devices

**Solutions:**
1. **Verify API URL**: Check browser Network tab - API calls should go to the shared server IP, not localhost
2. **Clear Browser Cache**: Clear localStorage and refresh
3. **Check Database**: Verify all devices are connecting to the same MongoDB instance
4. **Check Server Logs**: Look for errors in the server console

### Issue: Server IP changes frequently

**Solutions:**
1. **Set Static IP**: Configure your router to assign a static IP to the server device
2. **Use Hostname**: If your network supports it, use the device hostname instead of IP
3. **Use MongoDB Atlas**: Option 2 avoids this issue entirely

## Quick Checklist

- [ ] Server device has a static or known IP address
- [ ] Server is running and accessible from network (not just localhost)
- [ ] All devices have `client/.env` with correct `REACT_APP_API_URL`
- [ ] All devices connect to the same MongoDB instance
- [ ] Firewall allows port 5000 on server device
- [ ] CORS is configured correctly in `server/.env`
- [ ] Test: Register user on Device A, verify it appears on Device B

## Security Notes

- For production, use MongoDB Atlas or a properly secured database
- Don't use `CLIENT_ORIGIN=*` in production - specify exact origins
- Use strong `JWT_SECRET` in production
- Consider using HTTPS in production
- Don't expose MongoDB directly to the internet without proper security

## Next Steps

After setting up multi-device access:
1. Test user registration on different devices
2. Test admin dashboard to verify all users are visible
3. Test real-time features (chat) across devices
4. Consider deploying to a cloud service for permanent access

