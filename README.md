import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
import java.util.Random;

public class CatchGame extends JPanel {
    private static final int W = 480, H = 360, PLAYER = 28, TARGET = 20;
    private final Random rng = new Random();

    private int px = W / 2 - PLAYER / 2, py = H / 2 - PLAYER / 2;
    private int tx = 100, ty = 100;
    private int score = 0;
    private boolean up, down, left, right;

    public CatchGame() {
        setPreferredSize(new Dimension(W, H));
        setBackground(new Color(24, 26, 32));
        setFocusable(true);
        moveTarget();

        addKeyListener(new KeyAdapter() {
            @Override public void keyPressed(KeyEvent e) { setKey(e.getKeyCode(), true); }
            @Override public void keyReleased(KeyEvent e) { setKey(e.getKeyCode(), false); }
        });

        MouseAdapter mouse = new MouseAdapter() {
            @Override public void mousePressed(MouseEvent e) { movePlayerTo(e.getX(), e.getY()); }
            @Override public void mouseDragged(MouseEvent e) { movePlayerTo(e.getX(), e.getY()); }
        };
        addMouseListener(mouse);
        addMouseMotionListener(mouse);

        new Timer(16, e -> update()).start(); // ~60 FPS
    }

    private void setKey(int code, boolean pressed) {
        if (code == KeyEvent.VK_W || code == KeyEvent.VK_UP) up = pressed;
        if (code == KeyEvent.VK_S || code == KeyEvent.VK_DOWN) down = pressed;
        if (code == KeyEvent.VK_A || code == KeyEvent.VK_LEFT) left = pressed;
        if (code == KeyEvent.VK_D || code == KeyEvent.VK_RIGHT) right = pressed;
    }

    private void movePlayerTo(int mx, int my) {
        px = clamp(mx - PLAYER / 2, 0, W - PLAYER);
        py = clamp(my - PLAYER / 2, 0, H - PLAYER);
    }

    private void update() {
        int speed = 5;
        if (left) px -= speed;
        if (right) px += speed;
        if (up) py -= speed;
        if (down) py += speed;
        px = clamp(px, 0, W - PLAYER);
        py = clamp(py, 0, H - PLAYER);

        Rectangle playerBox = new Rectangle(px, py, PLAYER, PLAYER);
        Rectangle targetBox = new Rectangle(tx, ty, TARGET, TARGET);
        if (playerBox.intersects(targetBox)) {
            score++;
            moveTarget();
        }
        repaint();
    }

    private void moveTarget() {
        tx = rng.nextInt(W - TARGET);
        ty = rng.nextInt(H - TARGET);
    }

    private int clamp(int v, int min, int max) {
        return Math.max(min, Math.min(max, v));
    }

    @Override
    protected void paintComponent(Graphics g) {
        super.paintComponent(g);
        g.setColor(new Color(255, 196, 61));
        g.fillRect(tx, ty, TARGET, TARGET);

        g.setColor(new Color(86, 182, 246));
        g.fillRect(px, py, PLAYER, PLAYER);

        g.setColor(Color.WHITE);
        g.setFont(new Font("SansSerif", Font.BOLD, 16));
        g.drawString("Score: " + score, 12, 24);
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame frame = new JFrame("Catch the Square");
            frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
            frame.setResizable(false);
            frame.add(new CatchGame());
            frame.pack();
            frame.setLocationRelativeTo(null);
            frame.setVisible(true);
        });
    }
}
-game
