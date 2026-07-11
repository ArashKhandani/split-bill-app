# 🍽️ Eat-N-Split - Friend & Bill Splitter

A sleek and intuitive React application designed to help you manage your friends and split bills effortlessly. Whether you're sharing a dinner bill, a group gift, or any shared expense, this app keeps track of who owes whom.

![App Preview](https://rhsqp9.csb.app/)

## ✨ Features

- **Friend Management** – Add new friends with a name and profile image URL.
- **Bill Splitting** – Select a friend, enter the total bill, your share, and let the app compute the rest.
- **Balance Tracking** – Automatically updates balances so you always know who owes what.
- **Visual Status** – Green badge for friends who owe you, red for those you owe.
- **Responsive & Clean UI** – Built with a custom design system and smooth transitions.

## 🚀 Getting Started

### Prerequisites

- Node.js (v14 or above)
- npm or yarn

### Installation

1. Clone the repository:

```bash
git clone https://github.com/yourusername/eat-n-split.git
cd eat-n-split
```

2. Install dependencies:

```bash
npm install
# or
yarn install
```

3. Start the development server:

```bash
npm start
# or
yarn start
```

4. Open [http://localhost:3000](http://localhost:3000) to view the app in your browser.

## 🧩 How to Use

1. **Add a Friend** – Click the "Add friend" button, fill in the name and image URL, then confirm.
2. **Select a Friend** – Click on any friend from the list to open the bill split form.
3. **Split a Bill** – Enter the total bill amount, your share, and who paid the bill. The app will automatically update the balance.
4. **Check Balances** – Each friend card shows the current balance. Green means they owe you, red means you owe them.

## 🛠️ Built With

- **React** – UI library
- **CSS Variables** – Custom theming and styling
- **Grid & Flexbox** – Modern layout techniques

## 📁 Project Structure

```
eat-n-split/
├── public/
├── src/
│   ├── components/
│   │   ├── FriendList.js
│   │   ├── Friend.js
│   │   ├── FormAddFriend.js
│   │   ├── FormSplitBill.js
│   │   └── Button.js
│   ├── App.js
│   ├── index.js
│   └── styles.css   (included in this repo)
├── package.json
└── README.md
```

## 🎨 Color Palette

| Role        | HEX       |
|-------------|-----------|
| Lightest    | `#fff4e6` |
| Light       | `#ffe8cc` |
| Medium      | `#ffa94d` |
| Dark        | `#ff922b` |
| Positive    | `#66a80f` |
| Negative    | `#e03131` |

## 🤝 Contributing

Contributions are welcome! Feel free to submit issues or pull requests.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

## 🙏 Acknowledgements

- Inspired by the "Eat-N-Split" project from Jonas Schmedtmann's React course.
- Icons by [Font Awesome](https://fontawesome.com) (if used) or custom.

---

**Happy splitting!** 🧾
