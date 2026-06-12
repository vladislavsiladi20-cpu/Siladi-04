import javax.swing.*;
import java.awt.*;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;

public class Main {
    public static void main(String[] args) {
        // Диалоговое окно для выбора разрешения
        JFrame dialogFrame = new JFrame("Выбор разрешения экрана");
        dialogFrame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        dialogFrame.setSize(320, 140);
        dialogFrame.setLocationRelativeTo(null);
        dialogFrame.setResizable(false);

        // Панель с компонентами
        JPanel panel = new JPanel(new FlowLayout(FlowLayout.CENTER, 10, 20));
        JLabel label = new JLabel("Выберите разрешение:");
        String[] resList = {"640x480", "800x600", "1024x768", "1280x720", "1920x1080"};
        JComboBox<String> combo = new JComboBox<>(resList);
        JButton btnOk = new JButton("OK");

        // Действие при нажатии OK
        btnOk.addActionListener(new ActionListener() {
            @Override
            public void actionPerformed(ActionEvent e) {
                String selected = (String) combo.getSelectedItem();
                String[] wh = selected.split("x");
                int width = Integer.parseInt(wh[0]);
                int height = Integer.parseInt(wh[1]);

                // Закрыть окно выбора
                dialogFrame.dispose();

                // Создать главное окно с выбранным размером
                JFrame mainFrame = new JFrame("Главное окно – " + selected);
                mainFrame.setSize(width, height);
                mainFrame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
                mainFrame.setLocationRelativeTo(null);
                mainFrame.setVisible(true);
            }
        });

        panel.add(label);
        panel.add(combo);
        panel.add(btnOk);
        dialogFrame.add(panel);
        dialogFrame.setVisible(true);
    }
}
