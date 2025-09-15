# oddball-code-challenge-repo-1757937940742-doe-frontend-developer

# Coding Challenge

## Problem Description
Hi John, thank you for applying for the Frontend Developer position. In this challenge, you will build a simple responsive web application using React and TypeScript that showcases a list of users with some interactive features. This will help us evaluate your skills in building clean and maintainable code, as well as your testing abilities.

## Requirements
- Create a user interface that displays a list of users with their names and email addresses.
- Each user should have a button to toggle their details (show/hide).
- Implement state management using React hooks.
- Write unit tests for the components using Jest.
- Ensure the application is responsive and uses modern CSS practices.

## Technical Specifications  
- Use React for building the UI.
- Use TypeScript for type safety.
- Use CSS/SCSS for styling.
- Ensure the application can be run using a simple command (like `npm start`).
- The project should follow a Git workflow (you can simulate this in your local environment).

## Starter Files

### File 1: `src/App.tsx`
```typescript
import React from 'react';
import UserList from './UserList';
import './App.scss';

const App: React.FC = () => {
  return (
    <div className="app-container">
      <h1>User List</h1>
      <UserList />
    </div>
  );
}

export default App;
```

### File 2: `src/UserList.tsx`  
```typescript
import React, { useState } from 'react';

interface User {
  id: number;
  name: string;
  email: string;
}

const users: User[] = [
  { id: 1, name: 'John Doe', email: 'john@example.com' },
  { id: 2, name: 'Jane Smith', email: 'jane@example.com' },
  { id: 3, name: 'Bob Johnson', email: 'bob@example.com' },
];

const UserList: React.FC = () => {
  const [visibleUserIds, setVisibleUserIds] = useState<number[]>([]);

  const toggleUserDetails = (id: number) => {
    if (visibleUserIds.includes(id)) {
      setVisibleUserIds(visibleUserIds.filter(userId => userId !== id));
    } else {
      setVisibleUserIds([...visibleUserIds, id]);
    }
  };

  return (
    <ul>
      {users.map(user => (
        <li key={user.id} className="user-item">
          <div onClick={() => toggleUserDetails(user.id)}>
            {user.name}
          </div>
          {visibleUserIds.includes(user.id) && (
            <div className="user-email">{user.email}</div>
          )}
        </li>
      ))}
    </ul>
  );
};

export default UserList;
```

### File 3: `src/App.scss`
```scss
.app-container {
  padding: 20px;
  font-family: Arial, sans-serif;

  h1 {
    color: #333;
  }

  .user-item {
    cursor: pointer;
    margin: 10px 0;
    padding: 10px;
    border: 1px solid #ccc;
    border-radius: 5px;
    transition: background-color 0.3s;

    &:hover {
      background-color: #f0f0f0;
    }

    .user-email {
      font-size: 0.9em;
      color: #666;
    }
  }
}
```

## Sample Data
```csv
id,name,email
1,John Doe,john@example.com
2,Jane Smith,jane@example.com
3,Bob Johnson,bob@example.com
```

## Evaluation Criteria
- Correctness: Does the application function as expected?
- Code Quality: Is the code clean, maintainable, and well-organized?
- Responsiveness: Does the application look good on different screen sizes?
- Testing: Are the unit tests comprehensive and do they cover relevant scenarios?

## Submission Instructions
Please zip your project folder and submit it as a .zip file. Ensure all files are included, and the application can be run using `npm start`. Include your test cases in the submission.