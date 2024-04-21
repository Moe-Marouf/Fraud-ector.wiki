> Up until Sprint 3, our plan was to integrate our machine learning model with our web application by implementing our application using Django. Unfortunately, it proved a difficult task to transform our current web application to a web application serviced by Django. Upon searching for alternative solutions, we found Flask, another python web framework. Flask proved to be more suitable with our system and is capable of performing the same tasks as Django. 
##
Given our project's scope—deploying a logistic regression model to predict fraudulent transactions in real-time—Flask emerged as the superior choice over Django for several specific reasons:

1. **Streamlined Complexity**: Flask's lean approach to web development avoids the overhead associated with Django's comprehensive feature set, which was unnecessary for the microservices design of our fraud detection service.

2. **Customizability**: The micro-framework nature of Flask provides the flexibility to integrate specialized libraries essential for real-time data processing, which is central to our application's functionality.

3. **Performance Efficiency**: Flask's minimalistic design contributes to faster response times, crucial for processing and predicting transaction data swiftly to detect potential fraud.

4. **Deployment and Scalability**: Flask supports easier scaling and deployment in a microservices architecture, aligning perfectly with our separate-server deployment strategy to host the predictive model.


##
### Flask Application

- **Function**: Serves as the host for our logistic regression model, processing incoming JSON data from the Node.js website and returning prediction results.
- **Endpoint**: Configured to accept POST requests at `/predict`, handling these requests by predicting fraudulent activities based on the model's analysis.

### Node.js Website Interaction

- **Role**: Initiates transactions and collects user data.
- **Axios Integration**: Implements Axios for sending asynchronous POST requests to the Flask backend, which allows the frontend to remain responsive while waiting for predictions.


### Asynchronous HTTP Requests with Axios

- **Key Features**:
  - **Promise-Based Management**: Facilitates the handling of HTTP requests asynchronously, which is essential for non-blocking UI operations on our website.
  - **Interceptors**: Allows us to manipulate requests and responses for tasks like logging, authentication, and pre-processing, ensuring robust and secure data handling.

### Workflow

1. **Collect Data**: The Node.js frontend gathers transaction data.
2. **Send Data**: This data is packaged into a JSON object and sent via Axios to the Flask server's `/predict` endpoint.
3. **Receive Prediction**: Flask processes this data, and the logistic regression model generates a prediction, which is sent back to the frontend.
4. **Action Based on Prediction**: Depending on the prediction, actions such as blocking or flagging transactions are executed.

