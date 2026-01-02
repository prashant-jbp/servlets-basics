**simple, clear, beginner-friendly example of Cookie Handling in Java Servlet**, using **HTML as the front end** and **two servlets**.

---

## 🔹 What are Cookies?

Cookies are **small pieces of data stored in the user’s browser**.
They are used to:

* Remember user name
* Maintain login info
* Track user preferences

---

## 🔹 Flow of Our Example

1. User enters name in **HTML form**
2. **FirstServlet**

   * Reads name
   * Creates a cookie
   * Sends cookie to browser
3. **SecondServlet**

   * Reads cookie
   * Displays stored value

---

# 🧩 Project Structure

```
CookieDemo/
│
├── index.html
├── WEB-INF/
│   └── web.xml
│
├── FirstServlet.java
└── SecondServlet.java
```

---

# 🟢 1. HTML Frontend (index.html)

```html
<!DOCTYPE html>
<html>
<head>
    <title>Cookie Demo</title>
</head>
<body>
    <h2>Enter Your Name</h2>

    <form action="first" method="post">
        Name: <input type="text" name="username">
        <input type="submit" value="Save Cookie">
    </form>
</body>
</html>
```

---

# 🟢 2. First Servlet (Create Cookie)

```java
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;

public class FirstServlet extends HttpServlet {

    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        response.setContentType("text/html");
        PrintWriter out = response.getWriter();

        String name = request.getParameter("username");

        // Create Cookie
        Cookie ck = new Cookie("user", name);
        ck.setMaxAge(60 * 60); // 1 hour

        response.addCookie(ck);

        out.println("<h3>Cookie Created Successfully!</h3>");
        out.println("<a href='second'>Go to Second Servlet</a>");
    }
}
```

---

# 🟢 3. Second Servlet (Read Cookie)

```java
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;

public class SecondServlet extends HttpServlet {

    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        response.setContentType("text/html");
        PrintWriter out = response.getWriter();

        Cookie[] cookies = request.getCookies();
        String userName = "Guest";

        if (cookies != null) {
            for (Cookie c : cookies) {
                if (c.getName().equals("user")) {
                    userName = c.getValue();
                }
            }
        }

        out.println("<h2>Welcome, " + userName + "</h2>");
    }
}
```

---

# 🟢 4. web.xml Configuration

```xml
<web-app>

    <servlet>
        <servlet-name>FirstServlet</servlet-name>
        <servlet-class>FirstServlet</servlet-class>
    </servlet>

    <servlet-mapping>
        <servlet-name>FirstServlet</servlet-name>
        <url-pattern>/first</url-pattern>
    </servlet-mapping>

    <servlet>
        <servlet-name>SecondServlet</servlet-name>
        <servlet-class>SecondServlet</servlet-class>
    </servlet>

    <servlet-mapping>
        <servlet-name>SecondServlet</servlet-name>
        <url-pattern>/second</url-pattern>
    </servlet-mapping>

</web-app>
```

---

# 🔹 Output

* User enters name → cookie is stored
* Second servlet shows:

```
Welcome, Rinku
```

---

# 🔹 Important Cookie Methods

| Method                    | Use                    |
| ------------------------- | ---------------------- |
| `new Cookie(name, value)` | Create cookie          |
| `addCookie()`             | Send cookie to browser |
| `getCookies()`            | Read cookies           |
| `setMaxAge()`             | Set expiry time        |
| `getName()`               | Cookie name            |
| `getValue()`              | Cookie value           |

---

# 🔹 Cookie Limitations

❌ Client-side storage
❌ Max size ~4KB
❌ Not secure for passwords

---
