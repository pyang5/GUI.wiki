import java.awt.BorderLayout;
import java.awt.EventQueue;

import javax.swing.JFrame;
import javax.swing.JPanel;
import javax.swing.border.EmptyBorder;
import javax.swing.JMenuBar;
import javax.swing.JMenu;
import javax.swing.JMenuItem;
import javax.swing.JButton;
import java.awt.Color;
import java.awt.;
import javax.swing.SwingConstants;
import java.awt.Component;
import javax.swing.border.LineBorder;
import java.awt.Font;
import java.awt.Insets;
import javax.swing.border.CompoundBorder;
import javax.swing.border.MatteBorder;
import javax.swing.JLabel;


public class VlueLessGUI extends JFrame {

	private JPanel contentPane;

	/**
	 * Launch the application.
	 */
	public static void main(String[] args) {
		EventQueue.invokeLater(new Runnable() {
			public void run() {
				try {
					VlueLessGUI frame = new VlueLessGUI();
					frame.setVisible(true);
				} catch (Exception e) {
					e.printStackTrace();
				}
			}
		});
	}

	/**
	 * Create the frame.
	 */
	public VlueLessGUI() {
		setTitle("Clue-Less");
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		setBounds(100, 100, 900, 600);
		
		JMenuBar menuBar = new JMenuBar();
		setJMenuBar(menuBar);
		
		JMenu mnNewMenu = new JMenu("New menu");
		menuBar.add(mnNewMenu);
		
		JMenuItem mntmExit = new JMenuItem("Exit");
		mnNewMenu.add(mntmExit);
		
		JMenu mnToturial = new JMenu("Toturial");
		menuBar.add(mnToturial);
		contentPane = new JPanel();
		contentPane.setBackground(Color.WHITE);
		contentPane.setFont(new Font("Tahoma", Font.PLAIN, 11));
		contentPane.setBorder(new EmptyBorder(5, 5, 5, 5));
		setContentPane(contentPane);
		contentPane.setLayout(null);
		
		JButton btnNewButton = new JButton("Study");
		btnNewButton.setBorder(new LineBorder(new Color(0, 0, 0), 2));
		btnNewButton.setBounds(246, 57, 80, 80);
		contentPane.add(btnNewButton);
		
		JButton btnHall = new JButton("Hall");
		btnHall.setBorder(new LineBorder(new Color(0, 0, 0), 2));
		btnHall.setBounds(403, 57, 80, 80);
		contentPane.add(btnHall);
		
		JButton btnLounge = new JButton("Lounge");
		btnLounge.setBorder(new LineBorder(new Color(0, 0, 0), 2));
		btnLounge.setBounds(561, 57, 80, 80);
		contentPane.add(btnLounge);
		
		JButton btnLibrary = new JButton("Library");
		btnLibrary.setBorder(new LineBorder(new Color(0, 0, 0), 2));
		btnLibrary.setBounds(246, 211, 80, 80);
		contentPane.add(btnLibrary);
		
		JButton btnBilliard = new JButton("Billiard");
		btnBilliard.setBorder(new LineBorder(new Color(0, 0, 0), 2));
		btnBilliard.setBounds(403, 211, 80, 80);
		contentPane.add(btnBilliard);
		
		JButton btnDiningRoom = new JButton("DiningRoom");
		btnDiningRoom.setBorder(new LineBorder(new Color(0, 0, 0), 2));
		btnDiningRoom.setMargin(new Insets(2, 5, 2, 5));
		btnDiningRoom.setHorizontalTextPosition(SwingConstants.CENTER);
		btnDiningRoom.setBounds(561, 211, 80, 80);
		contentPane.add(btnDiningRoom);
		
		JButton btnConversatory = new JButton("Conservatory");
		btnConversatory.setBorder(new LineBorder(new Color(0, 0, 0), 2));
		btnConversatory.setMargin(new Insets(2, 5, 2, 5));
		btnConversatory.setHorizontalTextPosition(SwingConstants.CENTER);
		btnConversatory.setBounds(246, 366, 80, 80);
		contentPane.add(btnConversatory);
		
		JButton btnBallroom = new JButton("Ballroom");
		btnBallroom.setBorder(new LineBorder(new Color(0, 0, 0), 2));
		btnBallroom.setMargin(new Insets(2, 5, 2, 5));
		btnBallroom.setHorizontalTextPosition(SwingConstants.CENTER);
		btnBallroom.setBounds(403, 366, 80, 80);
		contentPane.add(btnBallroom);
		
		JButton btnKitchen = new JButton("Kitchen");
		btnKitchen.setBorder(new LineBorder(new Color(0, 0, 0), 2));
		btnKitchen.setMargin(new Insets(2, 5, 2, 5));
		btnKitchen.setHorizontalTextPosition(SwingConstants.CENTER);
		btnKitchen.setBounds(561, 366, 80, 80);
		contentPane.add(btnKitchen);
		
		JButton button = new JButton("");
		button.setBorder(new LineBorder(new Color(128, 128, 128), 3));
		button.setForeground(Color.BLACK);
		button.setBackground(Color.DARK_GRAY);
		button.setBounds(270, 134, 27, 80);
		contentPane.add(button);
		
		JButton button_1 = new JButton("");
		button_1.setForeground(Color.BLACK);
		button_1.setBorder(new LineBorder(new Color(128, 128, 128), 3));
		button_1.setBackground(Color.DARK_GRAY);
		button_1.setBounds(270, 289, 27, 80);
		contentPane.add(button_1);
		
		JButton button_2 = new JButton("");
		button_2.setForeground(Color.BLACK);
		button_2.setBorder(new LineBorder(new Color(128, 128, 128), 3));
		button_2.setBackground(Color.DARK_GRAY);
		button_2.setBounds(428, 134, 27, 80);
		contentPane.add(button_2);
		
		JButton button_3 = new JButton("");
		button_3.setForeground(Color.BLACK);
		button_3.setBorder(new LineBorder(new Color(128, 128, 128), 3));
		button_3.setBackground(Color.DARK_GRAY);
		button_3.setBounds(428, 289, 27, 80);
		contentPane.add(button_3);
		
		JButton button_4 = new JButton("");
		button_4.setForeground(Color.BLACK);
		button_4.setBorder(new LineBorder(new Color(128, 128, 128), 3));
		button_4.setBackground(Color.DARK_GRAY);
		button_4.setBounds(589, 134, 27, 80);
		contentPane.add(button_4);
		
		JButton button_5 = new JButton("");
		button_5.setForeground(Color.BLACK);
		button_5.setBorder(new LineBorder(new Color(128, 128, 128), 3));
		button_5.setBackground(Color.DARK_GRAY);
		button_5.setBounds(589, 289, 27, 80);
		contentPane.add(button_5);
		
		JButton button_6 = new JButton("");
		button_6.setForeground(Color.BLACK);
		button_6.setBorder(new LineBorder(new Color(128, 128, 128), 3));
		button_6.setBackground(Color.DARK_GRAY);
		button_6.setBounds(323, 86, 80, 27);
		contentPane.add(button_6);
		
		JButton button_7 = new JButton("");
		button_7.setForeground(Color.BLACK);
		button_7.setBorder(new LineBorder(new Color(128, 128, 128), 3));
		button_7.setBackground(Color.DARK_GRAY);
		button_7.setBounds(323, 240, 80, 27);
		contentPane.add(button_7);
		
		JButton button_8 = new JButton("");
		button_8.setForeground(Color.BLACK);
		button_8.setBorder(new LineBorder(new Color(128, 128, 128), 3));
		button_8.setBackground(Color.DARK_GRAY);
		button_8.setBounds(323, 395, 80, 27);
		contentPane.add(button_8);
		
		JButton button_9 = new JButton("");
		button_9.setForeground(Color.BLACK);
		button_9.setBorder(new LineBorder(new Color(128, 128, 128), 3));
		button_9.setBackground(Color.DARK_GRAY);
		button_9.setBounds(482, 86, 80, 27);
		contentPane.add(button_9);
		
		JButton button_10 = new JButton("");
		button_10.setForeground(Color.BLACK);
		button_10.setBorder(new LineBorder(new Color(128, 128, 128), 3));
		button_10.setBackground(Color.DARK_GRAY);
		button_10.setBounds(482, 240, 80, 27);
		contentPane.add(button_10);
		
		JButton button_11 = new JButton("");
		button_11.setForeground(Color.BLACK);
		button_11.setBorder(new LineBorder(new Color(128, 128, 128), 3));
		button_11.setBackground(Color.DARK_GRAY);
		button_11.setBounds(482, 395, 80, 27);
		contentPane.add(button_11);
		
		JLabel lblNewLabel = new JLabel("Prof. Plum");
		lblNewLabel.setBorder(new LineBorder(new Color(0, 0, 0)));
		lblNewLabel.setHorizontalAlignment(SwingConstants.CENTER);
		lblNewLabel.setBounds(134, 152, 70, 40);
		contentPane.add(lblNewLabel);
		
		JLabel lblMrsPeacoke = new JLabel("Mrs. Peacock");
		lblMrsPeacoke.setHorizontalAlignment(SwingConstants.CENTER);
		lblMrsPeacoke.setBorder(new LineBorder(new Color(0, 0, 0)));
		lblMrsPeacoke.setBounds(134, 311, 70, 40);
		contentPane.add(lblMrsPeacoke);
		
		JLabel lblMissScalert = new JLabel("Miss Scarlet");
		lblMissScalert.setHorizontalAlignment(SwingConstants.CENTER);
		lblMissScalert.setBorder(new LineBorder(new Color(0, 0, 0)));
		lblMissScalert.setBounds(486, 11, 70, 40);
		contentPane.add(lblMissScalert);
		
		JLabel lblMrsWhite = new JLabel("Mrs. White");
		lblMrsWhite.setHorizontalAlignment(SwingConstants.CENTER);
		lblMrsWhite.setBorder(new LineBorder(new Color(0, 0, 0)));
		lblMrsWhite.setBounds(486, 457, 70, 40);
		contentPane.add(lblMrsWhite);
		
		JLabel lblMrGreen = new JLabel("Mr. Green");
		lblMrGreen.setHorizontalAlignment(SwingConstants.CENTER);
		lblMrGreen.setBorder(new LineBorder(new Color(0, 0, 0)));
		lblMrGreen.setBounds(328, 457, 70, 40);
		contentPane.add(lblMrGreen);
		
		JLabel lblCol = new JLabel("Col. Mustard");
		lblCol.setHorizontalAlignment(SwingConstants.CENTER);
		lblCol.setBorder(new LineBorder(new Color(0, 0, 0)));
		lblCol.setBounds(667, 152, 70, 40);
		contentPane.add(lblCol);
	}
}
