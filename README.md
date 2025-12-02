# auth
класс для авторизации
using Npgsql;
using System.Security.Cryptography;
using System.Text;

public static class AuthManager
{
    // Текущий авторизованный пользователь
    public static User CurrentUser { get; private set; }
    
    public class User
    {
        public int Id { get; set; }
        public string Username { get; set; }
        public string Role { get; set; }
    }
    
    // Хеширование пароля
    public static string HashPassword(string password)
    {
        using (var sha256 = SHA256.Create())
        {
            var bytes = Encoding.UTF8.GetBytes(password);
            var hash = sha256.ComputeHash(bytes);
            return Convert.ToBase64String(hash);
        }
    }
    
    // Авторизация
    public static bool Login(string username, string password)
    {
        string hashedPassword = HashPassword(password);
        
        using (var conn = DbCarRepairWorkshop.GetConnection())
        {
            string query = "SELECT id, username, role FROM users WHERE username = @username AND password_hash = @password";
            using (var cmd = new NpgsqlCommand(query, conn))
            {
                cmd.Parameters.AddWithValue("@username", username);
                cmd.Parameters.AddWithValue("@password", hashedPassword);
                
                using (var reader = cmd.ExecuteReader())
                {
                    if (reader.Read())
                    {
                        CurrentUser = new User
                        {
                            Id = reader.GetInt32(0),
                            Username = reader.GetString(1),
                            Role = reader.GetString(2)
                        };
                        return true;
                    }
                    return false;
                }
            }
        }
    }
    
    // Выход
    public static void Logout()
    {
        CurrentUser = null;
    }
    
    // Проверка роли
    public static bool HasRole(string role)
    {
        return CurrentUser != null && CurrentUser.Role == role;
    }
    
    // Проверка любой из ролей
    public static bool HasAnyRole(params string[] roles)
    {
        if (CurrentUser == null) return false;
        return roles.Contains(CurrentUser.Role);
    }
    
    // Получение формы по роли
    public static Form GetFormByRole()
    {
        if (CurrentUser == null) return null;
        
        switch (CurrentUser.Role)
        {
            case "admin":
                return new AdminForm(); // Form для администратора
            case "manager":
                return new ManagerForm(); // Form для менеджера
            case "user":
                return new UserForm(); // Form для пользователя
            default:
                return new DefaultForm(); // Форма по умолчанию
        }
    }
}



############
форма автотризации
using System;
using System.Windows.Forms;

public partial class Form1 : Form
{
    // На форме:
    // TextBox txtLogin
    // TextBox txtPassword
    // Button btnLogin
    
    public Form1()
    {
        InitializeComponent();
        SetupForm();
    }
    
    private void SetupForm()
    {
        this.Text = "Авторизация";
        this.StartPosition = FormStartPosition.CenterScreen;
        txtPassword.UseSystemPasswordChar = true;
        btnLogin.Text = "Войти";
        
        // Обработчики событий
        btnLogin.Click += BtnLogin_Click;
        txtPassword.KeyPress += TxtPassword_KeyPress;
    }
    
    private void BtnLogin_Click(object sender, EventArgs e)
    {
        Authenticate();
    }
    
    private void TxtPassword_KeyPress(object sender, KeyPressEventArgs e)
    {
        if (e.KeyChar == (char)Keys.Enter)
        {
            Authenticate();
        }
    }
    
    private void Authenticate()
    {
        string username = txtLogin.Text.Trim();
        string password = txtPassword.Text.Trim();
        
        // Валидация
        if (string.IsNullOrEmpty(username))
        {
            MessageBox.Show("Введите логин!");
            txtLogin.Focus();
            return;
        }
        
        if (string.IsNullOrEmpty(password))
        {
            MessageBox.Show("Введите пароль!");
            txtPassword.Focus();
            return;
        }
        
        try
        {
            bool success = AuthManager.Login(username, password);
            
            if (success)
            {
                MessageBox.Show($"Добро пожаловать, {AuthManager.CurrentUser.Username}!\nРоль: {AuthManager.CurrentUser.Role}", 
                                "Успешная авторизация", 
                                MessageBoxButtons.OK, MessageBoxIcon.Information);
                
                // Открываем форму по роли
                OpenRoleForm();
            }
            else
            {
                MessageBox.Show("Неверный логин или пароль!", "Ошибка", 
                                MessageBoxButtons.OK, MessageBoxIcon.Error);
                txtPassword.Clear();
                txtPassword.Focus();
            }
        }
        catch (Exception ex)
        {
            MessageBox.Show($"Ошибка авторизации: {ex.Message}", "Ошибка", 
                            MessageBoxButtons.OK, MessageBoxIcon.Error);
        }
    }
    
    private void OpenRoleForm()
    {
        Form roleForm = AuthManager.GetFormByRole();
        
        if (roleForm != null)
        {
            // Настройка формы
            roleForm.StartPosition = FormStartPosition.CenterScreen;
            roleForm.FormClosed += (s, args) => 
            {
                // При закрытии формы возвращаемся к авторизации
                AuthManager.Logout();
                this.Show();
            };
            
            // Показываем форму и скрываем текущую
            this.Hide();
            roleForm.Show();
        }
    }
}

###########
по ролям формы
// Form для администратора
public partial class AdminForm : Form
{
    public AdminForm()
    {
        InitializeComponent();
        this.Text = "Панель администратора";
        // Добавьте свои контролы
    }
}

// Form для менеджера
public partial class ManagerForm : Form
{
    public ManagerForm()
    {
        InitializeComponent();
        this.Text = "Панель менеджера";
        // Добавьте свои контролы
    }
}

// Form для пользователя
public partial class UserForm : Form
{
    public UserForm()
    {
        InitializeComponent();
        this.Text = "Панель пользователя";
        // Добавьте свои контролы
    }
}

// Form по умолчанию
public partial class DefaultForm : Form
{
    public DefaultForm()
    {
        InitializeComponent();
        this.Text = "Главная панель";
        // Добавьте свои контролы
    }
}



#########
пример проверки ролей
// В любой форме можно проверять роль
public partial class SomeForm : Form
{
    public SomeForm()
    {
        InitializeComponent();
        
        // Показываем/скрываем элементы по роли
        if (AuthManager.HasRole("admin"))
        {
            btnAdminPanel.Visible = true;
        }
        
        if (AuthManager.HasAnyRole("admin", "manager"))
        {
            btnEditData.Visible = true;
        }
        
        // Отображаем информацию о пользователе
        if (AuthManager.CurrentUser != null)
        {
            lblWelcome.Text = $"Добро пожаловать, {AuthManager.CurrentUser.Username}";
            lblRole.Text = $"Роль: {AuthManager.CurrentUser.Role}";
        }
    }
    
    private void btnLogout_Click(object sender, EventArgs e)
    {
        AuthManager.Logout();
        this.Close();
    }
}

#########
program.cs
using System;
using System.Windows.Forms;

static class Program
{
    [STAThread]
    static void Main()
    {
        Application.EnableVisualStyles();
        Application.SetCompatibleTextRenderingDefault(false);
        
        // Всегда начинаем с формы авторизации
        Application.Run(new Form1());
    }
}
